# Crazy expansion board for the Gigatron

The goal of this expansion board is to provide an easy way to
experiment with all kind of hardware hacks for the Gigatron.
Hans61's help was invaluable to get this idea off the ground.
Yet this is still very experimental. Work in progress.


__Important update (2027): The CPLD programming has been changed to make this board more compatible with the normal Gigatron 128k. Please reprogram your cpld with the latest [main.jed](rtl/ise-main/main.jed) using [xcs3prog](https://github.com/matrix-io/xc3sprog) and either a [ft232h cable](https://digilent.com/shop/jtag-hs2-programming-cable/) or a [raspberry pi](https://anastas.io/hardware/2020/09/29/xc9500-cpld-raspberry-pi-xc3sprog.html).__



## 1. Idea

The core of the board is a XC95144XL CPLD with a 100 pins package
mediating access to a 512KB static RAM that is fast enough to perform
multiple reads or writes during a single Gigatron cycle. For instance,
in a single cycle, one could serve the Gigatron memory requests and
fetch pixels from the memory to drive the VGA output. Of course, and
this is the point of this board, we can easily change what the board
does by reprogramming the CPLD.

This CPLD is not very powerful by today's standards. The datasheet
describes it as roughly comparable to eight 54v18 GALs. Its main
advantage are its 5v-tolerant I/O pins and the free availability of
its software development suite. Another possible choice was the
ATF1508 which is a true 5v part and is slighlty cheaper. Alas there
are less free tools available to fully exploit the ATF1508...

![Board diagram](images/diag.png)

The board also contains a CY2302 zero delay PLL that takes the 6.25MHz
Gigatron clock and generates two additional clocks at 2x and 4x the
frequency with aligned phases. These fast clocks can be used to drive
the SRAM at a faster rate than the Gigatron CPU.

The last chip is a 74LVC244 buffer that sits between the 8 low bits
`A0..7` of the Gigatron address bus and the `RA0..7` wires that
connect the CPLD to the 8 low bits of the SRAM address bus. When the
74LVC244 outputs are active, the Gigatron `A0..7` go into both the
SRAM address bus and the CPLD ports `RA0..7`. When the 74LVC244
outputs are tri-stated, the CPLD has exclusive control of the SRAM
address bus. Of course one has to be careful to prevent bus contention
on these address lines.  This was useful to save CPLD I/O pins and
turned out to be trickier than I expected.

![Schematics](Schematics.pdf)

## 2. Layout

The board layout places all the SMT components out-of-sight on the
back side of the board. The visible side contains two connectors for
SPI devices using the SD Card breakout pinout, a JTAG connector to
program the CPLD, an expansion connector, and a good old 74HCT377 near
the OUT register because the VGA resistors are matched to that specific chip.

The v8d version of this board no longer relies on a SD card breakout but 
features a SD card socket. Since the CPLD already works in 3.3v, there
is no need for level translators. This changes gives more than enough 
space on the board to implement the analog part of the 8 bit audio output
and provide a new audio connector.

![Layout](images/layout.png)

![Front view](images/front.jpg)

![Back view](images/back.jpg)

Building such boards is discussed in directory [fab](./fab).


## 3. Usage

This describes the current CPLD programming.

__Updated for 2027__: This board is backward compatible with the [original 128k expansion](https://forum.gigatron.io/viewtopic.php?f=4&t=64) board design and its [reimplementation](https://github.com/hans61/Gigatron-TTL/tree/main/Expansion128k). It only offers two SPI ports because it repurposes the two two SPI select lines to banking. It does not implement the SPI polarity or the page zero banking of the [GAL based extension board](../extension-retro).
The following text only describes the features that are specific to this board.  Many of these features can be used with the regular Gigatron ROM. However things get better when one uses the `dev7v.rom` available in the [DEV7 rom repository](https://github.com/lb3361/gigatron-rom)


## 3.1. Extended banking

We want to use all 512K of memory while remaining maximally compatible
with existing software and allowing fast bank switches.


__Updated for 2027__: 
The four top bits of the control word are now dedicated to banking. Bits 7 and 6 contain the two low order bits of the bank number. Bits 5 and 4 contain the next two  bits of the bank number, but they are _negated_ for compatibility with previous practices. Therefore the 16 banks are selected by using the following control byte in `SYS_ExpanderControl`.
```
Banks 0 to 3:   0x3c, 0x7c, 0xbc, 0xfc,
Banks 4 to 7:   0x2c, 0x6c, 0xac, 0xec,
Banks 8 to 11:  0x1c, 0x5c, 0x9c, 0xdc,
Banks 12 to 15: 0x0c, 0x4c, 0x8c, 0xcc.
```

__Deprecated__:
For backward compatibility, the CPLD still implements the previous bank selection scheme using [extended
ctrl code](https://forum.gigatron.io/viewtopic.php?f=4&t=331) with device address 0xF. Information can be found in the repository history.



## 3.2. Video snooping

During each Gigatron cycle, the board has time to perform a read or write cycle
to serve the Gigatron and two additional read cycles. These extra read cycles
are used to feed pixels to the video output in a manner that is compatible
with the Gigatron operation.

* Native instructions that target the output register `OUT` only change
  bits 6 and 7 of the output register, which respectively represent the
  horizontal and vertical sync signals. The other bits are discarded.

* When a native instruction targeting the output register reads its
  input from a non-page-zero location in memory, the memory
  address is recorded and video snooping starts. During each Gigatron cycle,
  including the current one, pixel data read at the recorded address is
  fed into bits 0..6 of the output register, and the address is incremented.
  Any other output instruction stops this process.

This process is compatible with the existing ROM. Each of the
successive `or([Y,Xpp],OUT)` instruction that used to send
pixels to the output register now restarts the snooping process
at address `[Y,X]`. The final instruction of a scanline, `ld($c0,OUT)`
then stops the snooping process.

This scheme becomes a lot more interesting with the patched ROM
because it issues a single `or([Y,Xpp],OUT)` instruction at the
beginning of the scanline and a single `ld($c0,OUT)` instruction at
the end of the scanline. In the meantime, it executes vCPU
instructions while the video snooping logic feeds the successive
pixels into the VGA port.


## 3.3. Video banking and double resolution

Unlike the normal Gigatron, the video snooping logic does not only
read pixels from bank 0 or from the bank currently accessed by the CPU.
Pixels are read from a bank that depends on the contents of a four-bits
video banking register and also on the high bit of the scanline page number
in the Gigatron video Table located at address 0x100.

Assume the banking register contains bits `XXYZ` and assume the high
bit of the page number in the video table is `H`.  The video snooping logic
in fact reads two pixels during each Gigatron cycle, one from page `XXYH`
and another from page `XXZH` and feed them to the output register
at twice the Gigatron clock frequency.

* When bits `Y` and `Z` of the video banking register are identical,
  the two identical pixels combine into pixels with the usual horizontal
  Gigatron resolution of 160 pixels.

* When bits `Y` and `Z` are different, we obtain double resolutio
  scanlines with 320 pixels. Even and odd pixels are read from
  the same address in different banks `XXYH` and `XXZH`.

In addition to this double horizontal resolution, the patched ROM
provides means to double the vertical resolution. Each of the 120
ordinary lines of the Gigatron display is in fact scanned four times
using the same page number obtained from the video table. The
patched ROM optionally increments the page number
betweeen the second and third line. This means that each
entry of the video table at location 0x100 now describes
two lines located in successive pages in memory.

The video bank register can be written with an extended ctrl code
```
  SYS_ExpanderControl(  (XXYZ << 8) | 0xE0 );
```
The patched ROM feature that increments the page number is
enabled when bit 0 of location 0x0b is set (ex videoModeC location).


## 3.4. Extended audio

The center pin of the PWM header (or the XIN3 pin of the extension
header on earlier versions boards) outputs an average voltage in range
0.0 to 3.3V that depends linearly on the upper byte of the last
extended control code for device 13.  In other words,
```
  SYS_ExpanderControl( (x<<8) | 0XD0 );
```
sets an average voltage of x * 3.3 / 255 volts. This is achieved with
``bit-reversed`` pulse modulation scheme whose noise goes into
frequencies above 50kHZ.

When the Gigatron sound output is active, the patched ROM forwards
all 8 bits of the sound sample to this pulse modulation output.
The v8d board then applies a high pass filter to remove the DC component
and an active low pass filters that cuts frequencies above about 4KHz,
which is needed because the Gigatron only updates the samples at about 8kHz.


