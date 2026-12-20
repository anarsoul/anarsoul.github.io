---
# layout: post
title:  "Hantek scopes: from a firmware patch to a firmware of my own"
date:   2026-12-19 12:00:00 -0800
categories:
 - blog
tags:
 - oscilloscope
 - hantek
 - reverse-engineering
 - firmware
 - rust
toc: true
---

*Disclaimer: patching your scope's firmware can brick it. Everything below worked on my devices, your mileage may vary. Take a backup first.*

*A lot of the code and the reverse engineering described here was done with help from AI, with my review and guidance.*

It all started with a YouTube video. I ended up with a patched firmware for one scope, two oscilloscope apps written in Rust, a fixed USB bug in a third-party project, and eventually an open firmware of my own for Hantek's handheld scopes, written in Rust from scratch.

# It started with a video

A few weeks ago I watched [Adrian's Digital Basement video](https://www.youtube.com/watch?v=gU0FGii4Mjo) about [OpenOSC](https://github.com/bve/OpenOSC), an open-source firmware for Zoyi ZT703S/ZT706S handheld scopes. I don't have a Zoyi, but I do have a Hantek 2C72: a handheld 2-channel 70 MHz scope with a multimeter and (on D models) a signal generator. So the obvious question was: can OpenOSC run on it?

Short answer: no. After some digging it became clear that the Hantek is a very different beast:

- The MCU is much weaker. The Zoyi has an STM32H7B0, a Cortex-M7 at **200 MHz** with about **1.4 MB of RAM** and **16 MB of external SPI flash**. The Hantek has an STM32F103 (or a clone of it), a Cortex-M3 at **72 MHz** with **64 KB of RAM** and **512 KB of flash**. *Sigh* I wish it had 128K of RAM.
- On the Zoyi the ADC (MXT2088) sits on a parallel bus and the MCU reads it directly with DMA. On the Hantek, ADC control and capture are done by an FPGA: the MCU configures it, asks it for the samples and draws them.
- On slow time bases, the FPGA reduces the sample rate by simply dropping samples, not averaging them, and there's no filter in front of it. So a fast signal gets aliased into a capture at a slow time base. This cannot be fixed in software, only in the FPGA's gateware.

In theory, one could add an abstraction layer to OpenOSC to hide the differences, but these abstractions would leak everywhere: the whole capture pipeline is different. A direct port is out of the question, and a rewrite wasn't something I wanted to start with.

So instead I decided to look at what the stock firmware can do.

# Talking to the 2C72 over USB

The 2C72 has a USB port, and Hantek has a Windows-only app for it. I'm on Linux and macOS, so I looked for something open-source and found [hanteker](https://github.com/hkoosha/hanteker), a Rust project with the beginnings of USB protocol support, ported from [C code](https://github.com/lucaoli/Hantek). Unfortunately it didn't work well: some commands did nothing, some returned garbage, captures were unreliable.

Rather than guessing, I went to the source. Hantek publishes firmware updates as `.dfu` files, and the scope has ST's DFU bootloader, so the firmware can be read and written over USB without opening the device. I found a firmware dump and, with help from AI, reverse-engineered the USB protocol.

The protocol turned out to be simple. The scope shows up as `0483:2d42` with one vendor-specific interface and two 64-byte bulk endpoints: `0x02` for commands and `0x81` for replies. Every command is 10 bytes:

| Byte | Meaning |
| --- | --- |
| 0 | always `0x00` |
| 1 | always `0x0a` |
| 2–3 | function, little-endian |
| 4 | command (register) |
| 5–8 | value: 4 bytes, 2 × u16 or a u32, little-endian |
| 9 | usually `0x00` |

The function selects the subsystem and the direction: `0x0000` is scope settings, `0x0001` multimeter, `0x0002` generator, `0x0003` the device itself. Set the high byte (`0x0100`, `0x0101`, …) and you get the "read" counterpart, which makes the device reply. Within the scope function the commands are what you'd expect: channel enable, coupling, probe, scale, offset, time base, trigger source, slope, mode and level.

For example, enabling channel 1 is `00 0a 00 00 00 01 00 00 00 00`, and reading 1200 bytes of a capture is:

```
00 0a 00 01 16 58 02 58 02 00
```

Command `0x16` under function `0x0100`, with two u16 values the firmware adds up to get the number of bytes it should send (600 + 600 = 1200).

A couple of non-obvious things I found in the firmware:

- There is a "remote control" mode (function `0x0003`, command `0x05`). In it the device stops handling its own keys and screen, and captures come faster. Key presses get queued and can be read over USB.
- The firmware keeps track of the read position itself and trusts the host completely. Ask for fewer bytes than the current position, or for zero bytes, and it copies up to 255 bytes into its 64-byte reply buffer, right over its own settings. And then it saves the settings to flash. *Sigh*

The bad news: with the stock firmware you can't get more than about 5 captures per second. It's not a hardware limitation. The firmware just wasn't written for streaming: it sends a capture as one 64-byte packet per request, and after every capture it sets up the inputs again by pulsing their relays: a 50 ms pulse and 50 ms of waiting, for each channel, whether it's on or not. That alone is 200 ms per capture. 5 captures a second at most.

# Patching the firmware

If the firmware is the bottleneck, why not patch it?

The things that made it feasible:

- The bootloader doesn't check the application's integrity. The only CRC is in the `.dfu` file itself, and it's trivial to recompute.
- There is unused space in the flash right after the application. I checked that nothing reads or writes it: it's blank in dumps from two devices, and no code in the firmware references it.
- There is a bit of unused RAM at the top that no instruction touches.

So the patch is a small piece of C code compiled with GCC and placed into the first free flash page, plus a few hooks where the stock code jumps into it and back. It:

- sends a whole capture in one go instead of one packet per request, if the host asks for it by setting the last byte of the `0x16` command to `0x01`. Without that byte everything works as before, so stock apps are fine. A host finds out about the patch with a new device read command, `0x50`: the stock firmware answers an unknown device read with a copy of its previous reply, which is never the patch's answer;
- makes the restart timing configurable: a shorter relay pulse and settling time, and no pulse at all for a channel that is off;
- fixes a couple of firmware bugs along the way, e.g. occasional captures that were all `255`, and a request that made the stock firmware write samples over its own settings.

Result: about 32 captures per second with the default ("fast") timing at 500 ns/div, and a bit more with the "fastest" one, instead of 4–5. The USB on this chip is full speed only (12 Mbit/s), so there isn't much room left anyway: a 6000-byte capture already takes 35 ms to transfer.

# A GUI

A protocol library is nice, but I want to see waveforms. So I wrote a GUI in Rust with [egui](https://github.com/emilk/egui). It has the usual scope stuff: measurements, cursors, FFT, math, the multimeter and the generator. And it has the feature that turned out to be the most useful: graded retain (persistence), where traces of past captures are kept on the screen and colored by how often each point was hit.

It runs on Linux, macOS and Windows, and there's a virtual device for playing with it without a scope.

![hanteker GUI: a PDM signal with graded retain, 31.6 captures per second on "fast" at 500 ns/div](/assets/images/hantek/hanteker-graded.png)

Code (library, CLI, GUI and the firmware patch) is at [anarsoul/hanteker](https://github.com/anarsoul/hanteker). I've started submitting it to the [upstream project](https://github.com/hkoosha/hanteker), and part of it is already merged.

# Hantek 6022BE

All in all it worked well, but I wanted more. I have a Hantek 6022BE that has been sitting on my shelf for about 10 years. It's basically a 2-channel ADC with a USB 2.0 interface (a Cypress FX2LP), and all the processing is done on the host. No firmware in flash, the host uploads it every time the scope is plugged in.

![Hantek 6022BE, with the 2C72 next to it](/assets/images/hantek/6022be.jpg)

Out of the box the 6022BE has no AC coupling, so mine got the AC coupling mod, following the [instructions](https://github.com/OpenHantek/OpenHantek6022/blob/main/docs/HANTEK6022_AC_Modification.pdf) from OpenHantek6022.

![The 6022BE board with the AC coupling mod](/assets/images/hantek/6022be-ac-mod.jpg)

There is an excellent open-source app for it, [OpenHantek6022](https://github.com/OpenHantek/OpenHantek6022), with an open-source firmware by [Ho-Ro](https://github.com/Ho-Ro/Hantek6022API). But I liked the GUI I made for hanteker more. So I took Ho-Ro's firmware and built an app similar to hanteker on top of it: [rusty6022](https://github.com/anarsoul/rusty6022). It's at v0.2.0 now, with [ready-made builds](https://github.com/anarsoul/rusty6022/releases) for Linux, macOS and Windows.

# Graded retain finds a bug

![rusty6022: a PDM signal from an ESP32-C3 at 30 MSa/s with graded retain](/assets/images/hantek/rusty6022-pdm-graded.png)

This is the setup where the bug was caught. The screenshot was taken after the fix, so all the traces line up nicely. Also note 171 captures per second, a nice change after the 2C72.

If you're wondering why the PDM signal doesn't look square: that's aliasing. The 6022BE samples at 30 MSa/s at most, a square wave has a lot of harmonics, and with no filter in the 6022BE's front end, everything above the Nyquist frequency folds back below it. The "Smooth" checkbox adds to it: it draws the trace with sinc interpolation, which rings on the edges of a square wave. With the probe switched to 1X, which doesn't pass much above 6 MHz, the signal looks more square, but with slower edges.

With graded retain on and a PDM signal from an ESP32-C3 on the input, I noticed that every now and then a trace was shifted relative to the rest. A single capture looks perfectly fine, so you'd never notice it in a normal view, but with persistence a misplaced trace stands out immediately.

Digging into it showed that samples were lost after the first 2048 bytes of a block, sometimes later. To measure it I counted phase jumps of the 4 MHz PDM bit clock over 300 blocks: at 30 MSa/s about 3 out of 4 blocks had a jump.

There were two separate problems.

The first one is at the start of a block. The firmware's bulk endpoint has 2048 bytes of FIFO (4 × 512-byte buffers), which at 30 MB/s fill up in about 68 µs after the start command. If the host doesn't poll the endpoint in time, the FIFO is full, the GPIF stops writing, but the ADC keeps sampling, and those samples are gone. The firmware already uses the maximum buffering the FX2 allows for a bulk endpoint, so there's nothing to fix there. The beginning of a block just has to be thrown away. Hence `SETTLE_BYTES = 4096`: drop the first 4 KB of every block. It's in bytes, not samples, because OpenHantek used to drop 2528 samples: with two channels that's 5056 bytes and covers the gap, but with one channel it's 2528 bytes, and a gap after 2560 bytes ends up right next to the trigger.

The second one is in the middle of a block. Reading the whole block with one big bulk transfer every now and then leaves the FX2 FIFO without an IN token, and samples are lost at a packet boundary. In a 24 KB block at 30 MSa/s that happened about every 20 KB. The fix is to keep a pool of small transfers in flight: 64 transfers of 2 KB each, each one resubmitted as soon as it comes back. With that I saw no gaps in 900 blocks.

rusty6022 does both. I also reported it to OpenHantek6022 ([issue #485](https://github.com/OpenHantek/OpenHantek6022/issues/485)), and within two days Ho-Ro [fixed it](https://github.com/OpenHantek/OpenHantek6022/commit/dbbcc9986bc07d70450533779abeebaddbe62957) the same way in the app: the same `SETTLE_BYTES = 4096` and the same 64 × 2 KB queued reads. The firmware didn't need any changes.

# Writing my own firmware

While I was upstreaming the hanteker changes, I realized that the patched firmware is a dead end. I can't distribute it, since it's Hantek's code with my patch on top. And I'd guess 80% of the people who could use it won't patch it themselves. So I decided to see how realistic it would be to write a firmware of my own from scratch: [hantek2xx2-fw](https://github.com/anarsoul/hantek2xx2-fw).

## Documenting the hardware

The first step was to understand how the stock firmware talks to the hardware: the FPGA, the LCD, the keys, the multimeter chip, the relays, the battery, the flash. Again with help from AI, I went through the firmware dump and wrote it all [down](https://github.com/anarsoul/hantek2xx2-fw/tree/main/docs).

## A debug port

Reading code only gets you so far, so I opened the scope. It turns out the stock firmware prints debug output on a UART (PA9, 115200 baud). I found the pins with the 6022BE (it came in handy again), and did a small mod to bring TX and GND outside the case.

![UART mod: green is GND, yellow is UART TX](/assets/images/hantek/uart-mod.jpg)

Green is GND, yellow is TX.

The [stock firmware's output](https://github.com/anarsoul/hantek2xx2-fw/blob/main/docs/uart-2c72.log) is quite chatty: the bootloader says `bootloader start`, then the firmware prints the LCD ID, the whole calibration it reads from the FPGA, the FPGA registers it writes when you change the time base, and multimeter modes, some of them in pinyin (`DIAN ZU` is resistance, `TONG DUAN` is continuity). I'm so happy that AI can translate it for me nowadays.

One line was particularly interesting: `j_id = 1`.

## Four kinds of "STM32"

`j_id` is how the stock firmware tells which CPU it runs on. It reads the JEP106 manufacturer code from the CoreSight ROM table and sorts chips into four kinds:

| Kind | What it is |
| --- | --- |
| 0 | a genuine STM32F103 from ST |
| 1 | a copy that kept ARM's own JEP106 code |
| 2 | GigaDevice GD32F103 |
| 3 | no JEP106 code at all, most likely a Hangshun HK32F103 |

And the firmware does things differently depending on the kind: on kind 1 it disables interrupts while reading or writing the flash, on kinds 1 and 2 it turns off the FSMC clock before going into standby, and on kind 3 the internal voltage reference is 0.8 V instead of 1.2 V, so the battery voltage is calculated differently. Hantek obviously had fun with chip shortages.

You can tell which kind you have without opening the scope: the first digit of `PCB :` in the stock firmware's Sys Info screen is the kind plus one.

Mine says `j_id = 1`, so it's kind 3, a clone. That turned out to be a lucky coincidence.

## Rust and embassy

I wrote the new firmware in Rust with [embassy](https://embassy.dev), a lightweight async framework without an RTOS. If you've never heard of it, [this talk](https://www.youtube.com/watch?v=H7NtzyP9q8E) is a good introduction.

![One of the first tests: the new firmware draws a test picture on the LCD, the red board is a USB-to-UART adapter](/assets/images/hantek/first-test.jpg)

One of the first tests: the LCD is up and shows a test picture. The red board on the right is a USB-to-UART adapter for the debug output. Note that the UART is 3.3 V, so set the adapter accordingly.

embassy-stm32 has drivers for the STM32F103, but they are written for ST's chips, and the "clone" is not much of a clone. It's clearly meant to be register-compatible, but there are enough differences to break things. For example, writing 0 to the ADC's EOC flag doesn't clear it, so every conversion returned the result of the previous one: the battery read as the voltage reference and the other way around.

USB was worse. The first build with USB enabled froze solid. This is where the UART paid off: I traced the USB peripheral registers from the interrupt handler and printed them out. With embassy's driver, the USB interrupt fired endlessly with `RESET` set in `ISTR` while the bus was idle, and nothing else ever got to run, including the task that was supposed to handle the reset.

So I wrote [my own USB driver](https://github.com/anarsoul/hantek2xx2-fw/blob/main/src/usb_driver.rs). Along the way the UART traces showed more differences from ST's part:

- The endpoint registers keep their old values after a bus reset. ST's part clears them by itself, so the driver has to do it.
- Right after the peripheral comes out of reset, a write to `EP0R` doesn't take: it reads back `0000`. The same write 30 µs later works.
- After a SETUP packet without a data stage (e.g. `SET_ADDRESS`), the chip sends a zero-length packet to the host on its own, before the driver had a chance to put one there. The driver's own packet was never fetched, the address was never set, and the host gave up. Hangshun's own [application note](https://mcu.eetrend.com/content/2022/100561458.html) on USB enumeration seems to describe the same thing.
- With the bulk IN and OUT endpoints sharing one endpoint register, IN stopped working for good after a few hundred bytes, until a bus reset. I never figured out whether it's the chip or the driver, so now every endpoint except 0 has only one direction.

The driver works on genuine ST chips as well.

## Talking to the FPGA

The scope part lives in an FPGA, a Lattice MachXO2. The MCU talks to it over SPI at 18 MHz: write a register, read a register, read the samples. There are no interrupts and no ready line, the MCU just polls a status register. Simple enough, except that the gateware is clearly not without quirks, and even the stock firmware carries workarounds for them: it checks the end address of a capture for sanity, complains about `error data` on its debug port when a read comes back as all `0xff`, and rewrites some registers on every restart "just in case".

Measured with my firmware on the 2C72:

- **Reads.** About one SPI transfer in 200 is just not answered: every byte comes back as `0xff`. Asked again, the FPGA answers normally. Over 583 thousand reads it was one in 208.
- **Writes.** About one write in 214 is silently lost, and since there is no way to read a register back, you never know. A lost write never takes effect later either: it's gone. But if every write is sent twice, back to back, then none of 284 thousand was lost. So whatever makes the FPGA miss a transfer doesn't last until the next one, a few microseconds later.
- **Starting a capture.** The start command is a write too, so about once in 200 it isn't heard: the status still says "complete", and the host gets the previous capture once again. It can't be sent twice, since each write starts a new acquisition, but a start that was heard clears the "complete" bit immediately, so the firmware reads the status after every start and repeats it if needed.

![One of the first captures of the test signal with the new firmware](/assets/images/hantek/first-capture.jpg)

One of the first captures of the 1 MHz test signal with the new firmware. Note the `rd 19173 na 86` line: 86 reads out of 19173 were not answered by the FPGA, about one in 220.

Nothing on the MCU side changed these rates: not the SPI clock (18, 9 or 4.5 MHz), not delays around chip select of up to 20 µs, not the GPIO drive strength. The differences between the runs are no more than chance.

I have only a theory for why, and it's a classic one: crossing clock domains. Inside the FPGA there are (at least) two clocks that have nothing to do with each other: the SPI clock, which comes from the MCU, and the FPGA's own clock that runs the sampling logic. When a register is written over SPI, the new value has to be handed from one domain to the other. Doing that safely takes some care: a synchronizer of two or three flip-flops, a handshake, or a FIFO. If it's done naively, e.g. a one-cycle "write strobe" from the SPI side that the internal clock is supposed to catch, then everything depends on how the edges of the two clocks happen to line up. Most of the time it works. But every now and then the phases line up just so: the strobe falls between two edges of the other clock, or a flip-flop goes metastable, and the write is simply missed. Same for a read: the response isn't loaded into the shift register in time, and the MCU clocks out the idle `0xff`.

That fits what I see: the rate doesn't depend on SPI speed or timing, it's random (one in ~200, no pattern), and it doesn't last, so an immediate retry always works. It's only a theory, though: I haven't put a logic analyzer on the SPI lines, and I don't have the gateware sources.

So the new firmware simply works around it: every register write is sent twice, every read that comes back as all `0xff` is retried, the capture's end address is range-checked, and every start of a capture is verified. And it counts the retries, so I can see whether anything changes.

Another limitation is the capture size. The FPGA's sample memory is a 6144-byte ring, and that's all there is. How many samples go before and after the trigger is set by two registers, and with both channels on, the samples alternate, so it's at most 3072 per channel. With one channel it could be all 6144: that's the stock firmware's `Depth` option, 3K or 6K. That's tiny compared to pretty much any modern scope, but it is what it is: the samples go straight from the ADC into the FPGA's memory, and the MCU only gets to read them once the capture is complete.

On the MCU side, the capture task has a buffer of the same 6 KB to read the FPGA's memory into. My firmware always asks the FPGA for 3072 samples per channel, half before the trigger and half after. With two channels that's the whole ring and the whole buffer. With one channel only the first half of the buffer gets samples, and in the spectrum mode the second half is used as scratch space for the FFT: with 64 KB of RAM in total, every kilobyte counts. The full 6K for one channel simply isn't implemented yet. In theory it could be done for Y-T, where the FFT doesn't need that memory.

## A UI of my own

I never liked the stock firmware's UI. Everything takes a lot of key presses, and the menus are rows of four F-key cells where the F4 cell is a page switch: `1/2`, `2/2`... The Utility menu has five pages, and enabling measurements means paging through six pages of three items each. So rather than recreating Hantek's UI, I decided to design my own and think the UX through.

The model is simple: focus, not nested menus.

- **Scope**, **DMM** and **AWG** switch to that mode. That's all they do.
- In the scope, **Channel**, **Time**, **Trig** and the multi-function key move the focus to the channel, the time base, the trigger or the cursors and measurements. The focused field is outlined in the status bar, so it's always clear what the arrows will change.
- The **arrows** change what's in focus, the way they point: for a channel, Left/Right is V/div and Up/Down is the offset; for the time base, Up/Down is time/div and Left/Right moves the trigger position; and so on. Hold an arrow and it repeats with a growing step.
- **Enter** resets what the arrows move: offset to 0, trigger position to the center, trigger level to the middle of the signal.
- **F1–F4** are the options of the focused function, and each cell shows its current value: `Coupling DC`, `Probe 1X`, `BW limit Off`. A press cycles the value, and changes take effect immediately.

The screenshots are from the simulator, more on it below.

<div style="display: flex; gap: 1em; flex-wrap: wrap;">
  <img src="/assets/images/hantek/fw-scope.png" alt="The scope screen with the time base in focus">
  <img src="/assets/images/hantek/fw-channel.png" alt="The scope screen with channel 1 in focus">
</div>

**Menu** opens a proper menu: a list where all the items are visible at once, Up/Down to choose an item, Left/Right or Enter to change it. It only holds things you rarely change: backlight, persistence, sound, max sample rate, zero calibration and so on. V/div, time/div and the trigger have their own keys, so they're not in it.

The menu also has information about the device, what the stock firmware shows in Sys Info: firmware version, CPU kind, FPGA version, which calibration factors were found, battery, and the counters of FPGA link errors and retried reads. At first it was all on the same page, and later it moved to its own page, which F1 switches to.

<div style="display: flex; gap: 1em; flex-wrap: wrap;">
  <img src="/assets/images/hantek/fw-settings.png" alt="The settings menu">
  <img src="/assets/images/hantek/fw-settings-info.png" alt="Device information">
</div>

The multimeter got the same treatment: a large reading, min/max below it, and the F-keys for the function, AC/DC, relative mode and resetting min/max.

![The multimeter](/assets/images/hantek/fw-multimeter.png)

The scope became much nicer to use.

## SCPI instead of a vendor protocol

For talking to a computer I didn't want another proprietary protocol. OpenOSC uses [SCPI](https://github.com/bve/OpenOSC/wiki/SCPI-Reference), the text-based command language that lab instruments have spoken for decades, so I did the same. The scope shows up as a regular USB serial port (CDC ACM): `/dev/ttyACM0` on Linux, a COM port on Windows, no drivers needed. And you talk to it with plain text commands:

```
*IDN?
:CHAN1:SCAL 0.5
:TIM:SCAL 0.0002
:WAV:DATA?
```

You can poke at it with any serial terminal, or a few lines of Python.

The plan was to be fully compatible with OpenOSC, so that the same host software would work with both. Unfortunately, once again the Zoyi turned out to be too different from the Hantek for 100% compatibility: the screen is 10 divisions wide instead of 12, the V/div and time/div steps are different, the Hantek has GND coupling, a bandwidth limit and triggering on both edges, which the Zoyi doesn't, and so on. Fortunately the differences aren't big: the command names and the reply formats follow OpenOSC (and so Rigol's DS1000Z) wherever the firmware has the same function, and the extras are commands of their own. The [full reference](https://github.com/anarsoul/hantek2xx2-fw/blob/main/docs/scpi.md) says which is which.

The first GUI for the new firmware was a fork of my hanteker GUI: [hantek2xx2-gui](https://github.com/anarsoul/hantek2xx2-gui). Same UI, but SCPI underneath instead of Hantek's protocol, and as a bonus it experimentally supports the Zoyi with OpenOSC too.

![hantek2xx2-gui with the new firmware: 53 captures per second](/assets/images/hantek/hantek2xx2-gui.png)

Note the bottom right corner: 53 captures per second, compared to about 32 with the patched stock firmware.

It works the other way around too: I added experimental support for Hantek scopes running hantek2xx2-fw to [zoyi_gui](https://github.com/fletto2/zoyi_gui), a desktop app for the Zoyi scopes with OpenOSC. Support in OpenOSC Panel, a web UI for OpenOSC, is in the works.

## The simulator

hanteker had a virtual device built into the GUI (and so does rusty6022): a model of the scope written in the GUI's own code, for trying things out without hardware. I started with that, but soon realized it was a dead end. The code was duplicated between the firmware and the simulator, and a bug in the firmware didn't necessarily reproduce in the simulator, which kind of defeats the purpose.

So instead the firmware got a separate build target for the host: the same firmware, the same UI and SCPI code, running on a computer, with simulated hardware underneath: the FPGA, the LCD, the keys, the multimeter chip, the battery and the flash. It opens a window with the screen and the front panel keys, and you can pick what signals are on the inputs: sine, square, triangle, noise, DC, the generator's output, or a recorded sound as a PDM stream. Any bug in the UI or SCPI code shows up there exactly as it does on the device. And since the firmware runs on embassy anyway, running it on a PC is mostly a matter of embassy's `std` executor and a different set of drivers.

The virtual device is now gone from the GUI's code. Instead, the simulator listens for SCPI commands on a TCP socket (`127.0.0.1:5025` by default), and the GUI can talk to it there just like to a real scope over USB. The same port also speaks WebSocket (`ws://127.0.0.1:5025`), so apps running in a browser can talk to it too, such as [OpenOSC Panel](https://fyfar.github.io/openosc-panel/) once its support lands. To keep random web pages from operating the virtual scope, only pages from the local machine, from OpenOSC Panel, and from origins given with `--origin` are allowed.

![The simulator: a PDM signal on channel 1, the scope screen and the front panel buttons](/assets/images/hantek/simulator.png)

The controls at the top pick the signal fed to each channel. With `USB power` checked, the virtual scope is powered from USB; cleared, it runs on its battery. The darker traces on the screen are persistence: the firmware can keep earlier traces on the screen for 1 s, 5 s or until a setting changes.

## Zero calibration

The stock firmware has a self-calibration that finds where 0 V is for every V/div, but it apparently doesn't take everything into account. The most visible one: plugging in a USB cable moves the trace. A few tests showed that 0 V depends on more than the V/div:

* **USB power.** On USB power, from a computer or from a charger, the zero moves by the same number of offset DAC steps at every V/div, about 23 on my 2C72. That's up to 4.5 ADC counts at 10 mV/div. It's not the computer's ground: a cable without the 5 V line doesn't move the trace. It's not the charge current either: with a full battery that isn't charging, the zero still moves. It moves at once when the cable goes in and moves back at once when it comes out. With coupling GND the trace doesn't move at all, so the shift is most likely in the offset DAC or where its output is added, not at the input.
* **The ADC clock.** It depends on the FPGA's clock, not on the sample rate. From 5 µs/div down the FPGA runs at 100 or 125 MHz instead of 10 MHz, and the zero drops by up to 4 counts. Interleaved sampling shifts it again.
* **The number of channels.** With one channel on, the samples come out higher than with both, by about 1.5 counts on channel 1. The stock self-calibration measures that level with both channels on only.

So I wrote my own zero calibration. Disconnect the probes, pick `Zero calibration` in the menu, and in about a minute it measures the middle and the span at every V/div in both channel modes, the level with coupling GND, and the shift at each fast clock. It also remembers which supply it ran on. On the other supply it applies the default USB shift, and if it's run on both, it measures the shift of each channel.

Now the only thing my firmware takes from the stock one is the gain calibration: the factory measures one gain per channel, attenuator range and channel mode, 8 numbers. On my device they live in the UFM, the user flash memory of the FPGA, together with the serial number and the factors of the multimeter. Devices calibrated by older stock firmware may have them only in the MCU's flash. If the UFM has no gains, my firmware imports them from there once, into flash pages of its own. That path has only been tested in the simulator so far: my own device keeps its calibration in the UFM. Either way, the factory calibration is only read, never changed.

## Hantek's small lies

The ADC in these scopes is an AD9288: two 8-bit ADCs in one package, one per channel. Analog Devices makes it in three speed grades, by the suffix: -40, -80 and -100, for 40, 80 and 100 MSa/s per channel. 100 MSa/s is the fastest AD9288 there is.

The stock firmware clocks each half at 125 MSa/s from 200 ns/div down, a 25% overclock even for the -100. With one channel on, both halves sample it in turn (interleaved), and that's where the 250 MSa/s comes from.

But the part Hantek actually puts in the scope is the -40 grade. For it, 125 MSa/s is an overclock of more than 3 times. And it shows: on my 2C72 the samples at 125 MSa/s are noisy, off by two or three ADC counts, and some output codes almost never come up at all.

My firmware has a `Max sample rate` setting. The default is 200 MSa/s with interleaving, so each half runs at 100 MSa/s. It can also bring back 250 MSa/s, marked "over spec", or go down to 142.9 MSa/s or 76.9 MSa/s, which keeps an -80 or a -40 within its rating.

Interleaving itself can be turned off too, and then a single channel is sampled at half the rate. It has its own quirks: the two halves of the ADC differ slightly in offset and gain. The firmware corrects the offset, but the gain mismatch shows up in the FFT, more on that below.

## FFT on the device

With hanteker the spectrum view only existed in the GUI: the stock firmware can't compute an FFT. But now that the code is mine, nothing stops me from doing it on the device itself.

The real problem isn't the code, it's memory. 64 KB of RAM is tight. It's not even enough for a frame buffer: the screen is 320×240 in 16-bit color, 150 KB. That's why the UI draws the trace area, 320×200, in strips of 16 columns, 6400 bytes each, composed in RAM and sent to the LCD by DMA. There are two strips, so one is drawn while the DMA sends the other. The status bar above it and the F-key labels below are drawn straight to the LCD, and only the fields that changed.

There's no spare memory for an FFT buffer either. So the FFT is computed for one channel only, and the other channel is turned off. The sample buffer holds 6 KB, 3072 samples for each of the two channels, and with one channel on, its second half is free: that's where the FFT works, 1024 points with 24 bits each, exactly 3 KB.

![The spectrum of a 10 kHz square wave](/assets/images/hantek/fw-fft.png)

The spectrum has Hann, flat top and rectangular windows, linear or logarithmic frequency scale, averaging of 4, 16 or 64 spectra, and max hold. It's also where interleaving shows its quirk: the two halves of the ADC differ slightly in gain, and at 200 MSa/s that shows up as a mirror image of the signal at half the sample rate minus its frequency, 36 to 45 dB below it. Turning interleaving off gets rid of it, at half the sample rate.

## The multimeter

The multimeter turned out to be the simplest part. It's a separate chip, a CS7721, a clone of Fortune Semiconductor's FS9721-LP3: a complete 4000-count meter that normally drives an LCD by itself. The MCU doesn't measure anything. It selects the function through the chip's mode pins, "presses" its keys through shift registers, switches the input path, and reads the LCD segments the chip sends over its serial output. My firmware does the same as the stock one, plus a few checks: it drops bytes that are out of step and restarts the chip if no frames arrive.

Hold, relative mode and min/max are done on the MCU, not with the chip's own keys.

## A flasher

The scope's bootloader speaks DFU, so in principle any DFU tool will do. In practice I wrote my own flasher for Linux, Windows and macOS: `hantek-flash`, a command line tool, and `hantek-flash-gui`, the same with a GUI.

For users on Windows it replaces Hantek's tooling, which is really ST's DfuSe. It still needs the WinUSB driver installed once with [Zadig](https://zadig.akeo.ie), but nothing else. And it does a backup and a restore with one button each. That matters more than it seems: the backup of the whole flash is the way back to the stock firmware with its settings. The flasher reads the flash twice and saves the backup only if both reads match, and until there is a backup, it warns before every write.

For development it's simply faster than dfu-util. It reads what's in the flash first and erases and writes only the pages that changed, so after a small change to the firmware only a few pages get written. Verification is faster too. With DfuSe, every Set Address command costs a 100 ms wait, so instead of setting the address for each page, the flasher sets it once and reads consecutive pages as one run of blocks.

## The first user

Thomas became one of the early adopters of the firmware, and its first outside contributor. Thomas has a 2D42, the model with the generator, which my 2C72 lacks, so before that the AWG code had only ever run in the simulator. Thomas tested it on real hardware, every wave type, the amplitude, offset and frequency limits, and extended it:

* **Arbitrary waves.** A wave can be uploaded over SCPI (`SOUR:ARB:DATA`, as in OpenOSC). The four waves the stock firmware saved in its flash can be played too: Thomas decoded them from a backup of the 2D42's flash.
* **A new capture when the generator changes**, so a measurement right after `SOUR:FREQ` doesn't see the old frequency.
* **The 76.9 MSa/s limit** for the AD9288-40 from the section above.
* **DejaVu Sans** for all text on the screen, in place of the coarse bitmap font of embedded-graphics: CI builds a separate firmware with it for those who like smooth fonts. And a settings list split into two pages.
* **A more accurate peak frequency** in the spectrum with the Hann window.

On top of that, Thomas ran tests on the 2D42 that I couldn't run on mine: that the generator's register writes need sending twice too, and the zero calibration.

# Conclusion

It started with a question about whether OpenOSC would run on my Hantek. The answer was no, and I ended up with a lot more than a port: a documented USB protocol and a firmware patch for the stock firmware, two Rust apps for two Hantek scopes, a USB bug fixed in OpenHantek6022, and finally an open firmware of my own.

Today hantek2xx2-fw is made for the 2C42, 2C72, 2D42 and 2D72; so far it has been tried on a 2C72 and a 2D42. It's an oscilloscope with time bases from 5 ns/div to 500 s/div, roll and X-Y modes, measurements, cursors, persistence and an FFT. It's also a multimeter and, on the D models, a signal generator with arbitrary waves. It's controlled over SCPI, calibrates its own zero, and doesn't overclock the ADC as hard as the stock firmware does. And thanks to the simulator, most of it can be tried without a scope at all.

Neither hantek2xx2-fw nor hantek2xx2-gui has a release yet; the GUI will be released together with the firmware. The firmware is waiting for its own USB product ID to be allocated (for now it uses the `1209:0001` test ID from pid.codes) and for changes to its SCPI to accommodate OpenOSC Panel. Until then, daily builds of both can be downloaded from the Actions tab of the [firmware](https://github.com/anarsoul/hantek2xx2-fw/actions) and [GUI](https://github.com/anarsoul/hantek2xx2-gui/actions) repositories.

And it's not finished: [PLAN.md](https://github.com/anarsoul/hantek2xx2-fw/blob/main/PLAN.md) has what's left to do, and [UNTESTED.md](https://github.com/anarsoul/hantek2xx2-fw/blob/main/UNTESTED.md) what hasn't been tried on a device yet. If you have one of these scopes, give it a try, but back up the flash first: the backup is your way back to the stock firmware. Bug reports, test results from other models, and pull requests are welcome. Thomas has shown that one user with a different model can move a project a long way.

One more thing. I didn't really need an oscilloscope for its own sake: I needed it for another project, onebitdawn. But that's a story for the next post :)
