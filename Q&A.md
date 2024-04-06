## Q&A
* Q: **How to run rom files?**<br/>
  A: That deserves a [howto section](Howtos#how-to-run-roms)
* Q: **How to mount a .dsk (floppy disk image) that's stored on a micro-SD card?**<br/>
  A: That too deserves a [howto section](Howtos#how-to-run-disk-images)
* Q: **Are any/all dip-switch/keyboard options reachable from MSX by software, e.g., a .BAT program?**<br/>
  A: yes, using [switched I/O](https://map.grauw.nl/resources/msx_io_ports.php#switch_io)<br/>
  This is documented in the [OCM-PLD Pack](https://gnogni.altervista.org/ocm/20221127%20OCM-PLD%20Pack%20v3.9.1%20by%20KdL.7z) at `docs/switched io ports revision 11.pdf`<br/>
  See column on the right ("SMART COMMANDS TABLE"), hex values.
  The `SETSMART` tool executes one or more of these commands, e.g.:
    * `SETSMART -F8FD`: Warm reset with OCM-BIOS reload
    * `SETSMART -0a0f33`: CPU 8.06MHz, Set External Slot-1 + Internal SCC-I Slot-2, Lock Slot-1 & Slot-2 Toggles
    * `SETSMART -FB`: Cold reset
* Q: **What 'custom speeds' are available for the CPU?**<br/>
  A: `SETSMART` command value 04-0A Set Custom Speed to 4.10,4.48,4.90,5.39,6.10,6.96,8.06MHz
* Q: **Is there a 'safe mode' that starts software that won't run with the standard settings?**<br/>
  A: Not as such, but you could try this:
      ```
      SETSMART -030B40   ' CPU & external bus at 3.58MHz, Turbo MegaSD Off 
      MAPPER             ' disables MSX-DOS2 memory mapper
      BASIC AUTOEXEC.BAS ' .. or another command to start the application
      ```
* Q: **Can the display settings be influenced by software?**<br/>
  A: yes, for example with the following two commands:
    * `SETSMART -18`: Set Display Mode 15kHz RGB with Audio Out (i.e., SCART)
    * `SETSMART -D0`: Force NTSC Mode (i.e., 60Hz)
* Q: **What is the maximum usable μSD-card storage size?**<br/>
  A: depends on MegaSDHC vs. Nextor:
    * using SD-BIOS with Nextor: FAT16 4GiB * 255 partitions => almost 1TiB
    * preinstalled firmware: probably just one partition of 4GiB
* Q: **Which OneChipMSX device variants exist?**<br/>
  A: There is the original (blue transparent) Japanese [OneChipMSX ("OCM")](https://www.msx.org/wiki/One_Chip_MSX) (2006),
  Korean and Brazilian [Zemmix Neo](https://www.msx.org/wiki/Zemmix_Neo) (2013-2018),
  metal case [SX-1](https://www.msx.org/wiki/8bits4ever_SX-1) (2018),
  3D printed case [SX-1 mini+](https://www.8bits4ever.net/product-page/sx-1-mini-msx2-fpga) (2020-2023),
  transparent case [SM-X](https://www.msx.org/news/hardware/en/get-in-touch-with-the-new-smx) (2019-?),
  SM-X Mini (no longer supported by OCM-PLD)
  and the [SX|2](https://www.8bits4ever.net/product-page/sx2-msx-fpga) (2021-now).
  I'll use the term MSX++ to describe them all for the remainder of this document.
  All are supported by KdL's OCM-PLD firmware.<br/>
  The following Machine Ids are defined - displayed by `samples/ocmstat.asc` in the OCM-Extra Pack:
  * 0: 1chipMSX
  * 1: Zemmix Neo/SX-1 and related
  * 2: SM-X/MC2P
  * 3: SX-2
  * 4: SM-X Mini/SMX-HB
  * 5: Altera DE0/DE1 ("DE0CV")
* Q: **Is there information about the original OneChipMSX, and its prototype, the ESE MSX3?**<br/>
  A: Yes, check out, e.g.:
  * http://msxbanzai.tni.nl/computers/ese3.html (plaintext HTTP only!)
  * https://www-hat-hi--ho-ne-jp.translate.goog/tujikawa/esepld/index.html?_x_tr_sch=http&_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-US&_x_tr_pto=wapp
  * http://www.msx.d4e.co.jp/1chipmsx.html (plaintext HTTP only! Also, Google translate seems to have issues translating?)
* Q: **What does the SX2 add compared to SX1?**<br/>
  A: SX2 adds a DC power connector, autofire, OPL/YM3526,OPL2/YM3812,OPL3/YMF262, PS/2 mouse port,
  separate 3.5mm TRS jack tape connector and 3rd "cartridge slot" IDC connector.
* Q: **What's this "KdL firmware" mentioned in a few documents on Google Drive?**<br/>
  A: the internal software (burned to FPGA) that mimics the hardware of an MSX2+ (or Turbo-R) device.
  There are variants for all MSX++ devices.
  It can be tailored for PS/2 host keyboard (BR, ES, FR, IT, US, JP) and EPBIOS type (single or dual).
  SM-X and SX-2 support more features as they are based on the more powerful Cyclone IV-E series FPGA.
  The others run on a Cyclone I series FPGA.
  You can build the firmware yourself, and upload it via a μSD card.
  But that voids all warranty and might brick your device, so be sure you know what you're doing!
* Q: **What does EPBIOS mean?**<br/>
  A: An abbreviation for "[EPCS](https://community.intel.com/t5/Programmable-Devices/What-exactly-does-EPCS-and-EPCQ-stand-for-on-Altera-devices/m-p/134461) BIOS".
     With EPCS meaning "Erasable Programmable Configurable, Serial" or "Enhanced Programmable Configuration, SPI flash"?<br/>
     It's all MSX BIOS ROMs burned into a (flashable) [EPROM](https://en.wikipedia.org/wiki/Eprom) (e.g. EPCS16) that is part of (or connected to?) the Altera Cyclone FPGA chip.
     The OCM-PLD code mentions EPCS1, EPCS4, EPCS16, EPCS64 & EPCS128, the number referring to the ROM size in Mbit, i.e., 128KiB through 16MiB. 
     (I'm not sure how EPCS1 with 128KiB would work, given that EPBIOS is 512KiB large...)
     SDBIOS Pack tool `READSID.COM` will tell you which is inside your device.
* Q: **How to enable Wi-Fi?**<br/>
  A: The 8bits4ever site just says "Internal ESP-01 Wi-Fi module (Requires SD-BIOS)", which wasn't much help to me. But read on!
* Q: **What's this SD-BIOS?**<br/>
  A: An alternative BIOS ROM set for your MSX++. It is 512KiB large. As the name implies, you load it onto a μSD-card.
  And you can customize it!
  See [the howto](Howtos#how-to-install-sd-bios) for more info.
* Q: **But my MSX++ already boots without a BIOS on μSD-card. Why would I need or want an SD-BIOS?**<br/>
  A: SD-BIOS has a few features you don't get with the built-in EP-BIOS:
    * Nextor DOS
    * Choose the boot logo
    * Choose character map: Yen, Backslash or Western
    * Internet via ESP8266 Wi-Fi
    * Saving RTC CMOS data
    * (experimental) Turbo-R (or any MSX that fits into the [slotmap](slot-layout))
* Q: **Turbo-R?**<br/>
  A: Yes! Although experimental, so YMMV, but it boots & runs just fine.
  The firmware supports R800 and PCM out, but not MSX-MIDI, R800 LED nor mic.
  A few additional details:
    * Booting to BASIC reports "MSX BASIC version 4.1"!
    * `ECHO %_MSXVER%` says "Turbo-R"!
    * [HRA's CHGCPU tool](https://github.com/hra1129/msx_tools/tree/main/chgcpu) supports R800 ROM & DRAM modes (`/1` and `/2`) -
      and correctly refuses option `/3` stating the device is not FS A1-FX/(W)SX-compatible.
    * The MSX++ LEDs don't indicate the R800 turbo mode.
    * The BASIC MIDI drum command [_MDR](https://www.msx.org/wiki/CALL_MDR) does not seem to be working (although the BIOS does contain the code for it)
    * [_CHGCPU](https://www.msx.org/wiki/CALL_CHGCPU) from [DM-System2 BASIC](https://www.msx.org/wiki/DM-System2_BASIC) 
      which [can be downloaded](https://www.gigamix.jp/ds2/download.html)
      does not work;
      installing works fine on MSX2+ (but has no function, as `_CHGCPU` only works for R800 - not Pana Turbo mode like `CHGCPU.COM`)
      but halts while installing on Turbo-R SD-BIOS.
      (It does work on openMSX Turbo-R.)
    * Turbo-R timer at I/O ports 0xE6 & 0xE7 is implemented
    * TurboR Pause at I/O port 0xA7 is implemented
    * TurboR PCM at I/O ports 0xA4 & 0xA5 is implemented
    * MSX-MIDI at I/O ports 0xE8-0xEF is partially implemented -- 0xE9 is handled as `midi_dout_s`.
      But I'm not sure what that does...
* Q: **Which MSX standards are supported by the OCM-PLD/MSX++ firmware?**<br/>
  A: All! MSX 1, 2, 2+ and Turbo-R (experimental) all run when loaded as [SD-BIOS](Howtos#how-to-install-sd-bios).
     Use `make-sdbios.sh` (Linux/macOS) option 7 to create one for your own MainROM & SubROM.
     Even [C-BIOS](https://cbios.sourceforge.net/) is supported.
     There are a few limitations:
     * MegaSDHC does not support MSX1; Nextor does.
     * SD-BIOS has a [fixed slot layout](slot-layout#msx-bios-rom-layout); the romset you use must support that
       * C-BIOS must be booted in a special way because of this - read on 
* Q: **How to boot C-BIOS?**<br/>
  A: (Beware: this process is a bit cumbersome. Nice to see that it's possible - but it's not very practical.)<br/>
     Note that [C-BIOS](https://cbios.sourceforge.net/) is an Open Source implementation of the MSX BIOSes.
     In OpenMSX, it only supports ROM-based software - that would translate to _real_ cartridges inserted onto your MSX++.
     [C-BIOS still is in need of developers](https://www.msx.org/news/emulation/en/c-bios-developers-wanted) to support BASIC and Disk.
     (C-BIOS 0.29a, 2018, does contain a basic & disk ROM. Not sure what the status of that is...)<br/>
     Use `make-sdbios.sh` (Linux/macOS) option 8 to create an OCM-BIOS.DAT file for C-BIOS, with MSX-MUSIC and MegaSDHC or Nextor.
     Wi-Fi, the C-BIOS logo and Kanji ROM are not supported due to slot mapping limitations.<br/>
     Put this SD-BIOS on the card, together some utils.<br/>
     DO NOT insert the μSD card, and boot your MSX++. Only after BASIC starts, insert the card.
     Type `_SYSTEM`, then `SETSMART -F8F9FD` to start C-BIOS (requires firmware 3.9.1).<br/>
     Note:
     * `F9` signals to boot with slot 0 unexpanded, which is what C-BIOS requires.
     * as I don't have firmware 3.9.1, I'm not able to test - but assume Nextor/MegaSDHC just work
     * If you want to use C-BIOS as on openMSX: insert a cartridge before turning it on, with dip switches 4-5-6 set to disable the slots;<br/>
       directly after the `SETSMART` command (which triggers a reboot),
       press Shift-F12/ScrollLock to enable the correct slot
* Q: **What tools are available?**<br/>
  A: that deserves its [own section](tools#what-tools-are-available)
* Q: **What contents is available at [KdL's site](https://gnogni.altervista.org/)?**<br/>
  A: excluding some specials, that is:
    * MSX-DOS v2.4X (private link)
    * OCM-PLD Pack - Firmware, [source code](https://github.com/gnogni/ocm-pld-dev), docs and tools for 1chipMSX/Zemmix Neo/SX-1 and SM-X/SX-2
        * also contains all older versions
        * unless you want to develop/flash your own OCM-PLD, this package contains little that is not already in the SDBIOS Pack except some docs:
            * dip-switch user manual (for 1st & 2nd gen. devices separately)
            * hardware fixes for various devices
            * joystick to midi cable
            * startup processing explanation, including how the SD-BIOS boots
            * switched I/O-ports explanation
    * OCM-EXTRA Pack - "Utilities to make the most of OCM-PLD" - mostly just a subset of SDBIOS pack, 
      adding (in `samples\scripts`) example starter scripts for a few games (using tools `EP.COM`, `MGLOAD.COM`, `MGLOCM.COM` and `SRI.COM` (SofaRunIt))
      and in `samples` a few BASIC (ASCII) examples how to interface with the OCM-PLD firmware.
      Plus assembly sources for the utils that interface with the OCM-PLD firmware.
    * OCM-SDBIOS Pack (private link) - many precreated BIOSes, plus scripting to create your own
      * file location & name pattern: `sdbios-{k|n}3{3|4|8}[-wifi]/{zemmix-neo|...}/k38zneok.{wst|yen|bsl}`
        * .. which denotes: `sdbios-<disk: Nextor or MegaSDHC><PLD-version><wifi>/<logo>|<generation>/<disk><PLDv><logo>.<charset>`<br/>
          (KUN Basic is always the same)
        * all of these files are 512KiB in size
    * ESP8266 Wi-Fi Support Pack - Wi-Fi custom firmware by ducasp - useful only for developers or if your MSX++ device does not come with ESP8266 built-in
    * Monitor ratiofix
    * Software tools to build & flash your own firmware
* Q: **Which cartridge slot is 1/A, and which is 2/B?**<br/>
  A: top = 1/A, back/side = 2/B
* Q: **How to use MIDI out?**<br/>
  A: see [howto](Howtos#how-to-use-midi-out)
* Q: **Is there a software RESET command?**<br/>
  A: Yes, just enter [`RESET`](https://www.msx.org/wiki/RESET_%28MSX-DOS_2%29) in a command prompt or .BAT file.
  It's [built into `COMMAND2.COM` v2.40](https://www.msx.org/wiki/MSX-DOS_Internal_Commands).
  More info: `HELP RESET`.<br/>
  You can also use `SETSMART` or `GETRESET` tools for MSX++-specific reset variants; see question above & [tools list](tools).
* Q: **Does the firmware have an officially MSX-licensed logo?**<br/>
  A: Yes. From KdL's site:
  _"The MSX++ logo was officially granted to the OCM-PLD firmware by 西 和彦 [Mr. Kazuhiko Nishi] on 2022/Jul/21st.
  Starting with v3.9.1.
  Unofficial MSX3 and MSX3+ logos have been archived for disambiguation and out of respect for Mr. Nishi's MSX3 project.
  MSX++ compatibles \[must] support switched I/O port extension ID 0xD4 (212)."_
* Q: **Can I insert my own logo?**<br/>
  A: That's not easy! I was hoping to script some 'png2logo-rom' tool.
  But looking at `make/roms/src/official_msx++_logo_v1.3_20220827/` inside the SD-BIOS Pack, I noticed `knmsxppl.asm`.
  It compiles to 1635 Bytes `knmsxppl.bin` which is injected at address range 399d-3fff into `make/roms/knmsxppl.rom`.
  Comparing that with other `kn*.rom` files (there are 12) reveals that indeed only these 1635 Bytes differ.
  Those 1635 Bytes contain a _program_ that generates the logo.
  You might be able to tweak `knmsxppl.asm` for your own logo; it's a generic 'plotter' that draws horizontal strokes.
  It will take some work to compile it, inject it into a `kn*.rom` and bundle an `OCM-BIOS.DAT`.
  Note that the code for the other 11 is not provided.
* Q: **What is the function of the yellow jumper on the bottom of the SX1Mini+?**<br/>
  A: To disable the Wi-Fi module
* Q: **What is the VGA/RGB DB15 connector pinout?**<br/>
  A: for SX1-mini+ rev 6.5 - others may differ:<br/>
  1=R<br/>
  2=G<br/>
  3=B  (Composite output prior to rev6.1+?)<br/>
  9=5v VCC (for blanking)<br/>
  13=Hsync (Csync in RGB 15kHz mode)<br/>
  14=Vsync (MONO audio in RGB 15kHz mode)<br/>
  5-6-7-8-10=GND<br/>
  4-11-12-15=not connected<br/>
  (source: 8bits4ever)<br/>
  For Composite & RGB video, a CRT monitor is recommended
  (but it actually looks okay on an LCD).
* Q: **How to use the VGA connector for audio?**<br/>
  A: set video output to RGB 15kHz, either by flipping dip switches 2&3 to OFF / ON before turning on the device, 
  or by pressing Print Screen until the RGB mode is active.<br/>
  (`SX1mini+.pdf manual`, status LEDs 6/7 OFF/ON: _"15khz RGB+Audio through VGA connector"_
  and keyboard: _"\[(SHIFT+)PRINTSCREEN] Changes video output CVBS/S-Video, SCART, VGA 31KHz, VGA+ 31KHz"_)<br/>
  Mono audio will then be available on pin 14.<br/>
  Note: you need a good quality cable, or the audio might sound bad.<br/>
  (source: 8bits4ever)<br/>
  BTW: I was not able to confirm this. I hear nothing at all...
* Q: **What cable to use for VGA-to-SCART-plus-mono-audio?**<br/>
  A: 8bits4ever recommends [RetroCables' "Cable RGB-SCART Zemmix Neo"](https://retrocables.es/en/msx/242-13-cable-rgb-scart-zemmix-neo.html#/14-activacion-usb)
  which comes with a white RCA (cinch) mono audio connector.
  It must be externally powered; can be either a 9V battery or (5V) USB.
  See also [this discussion on MRC](https://www.msx.org/forum/msx-talk/hardware/zemmix-too-dimmed-with-rgb-scart-cable).
  The audio doesn't work for me - but that might be specific to my SX1 rev6.5?
  Video looks slightly better, even on my LCD - with VGA, some vertical lines are wider than others.
  That problem is not there on the same monitor with this SCART cable.
  A CRT monitor is recommended for the best results.
* Q: **How are the 3.5mm TRRS audio jack wires connected?**<br/>
  A: depending on audio mode:
    * mono (default; `SETAUDIO.COM /m`): both left & right output internal & cartridge slot 1+2 sounds
    * pseudo-stereo (`SETSMART -3E` or `SETAUDIO /s`):
        * white/left - cartridge slot 1+2 sounds, red/right - internal sounds
    * cassette ('CMT') enabled (SCROLL LOCK key or `SETSMART -28` command; not on SM-X/SX-2 or Turbo-R):
        * white/left: music; red/right: tape in & out
* Q: **What does CMT mean?**<br/>
  A: At first I thought of Cassette Motor Toggle
  (real MSXes have a relay to start/stop the tape motor by 'remote control')
  but that doesn't make sense, as there is no [DIN8 plug](https://www.msx.org/wiki/Data_Recorder_connector) on an MSX++,
  or any other way to send that signal.
  I guess it just means [Cassette Magnetic Tape](https://www.acronymattic.com/Cassette-Magnetic-Tape-(CMT).html),
  an abbreviation I found in a few places.
  It doesn't seem to be a very common term, though.
  Anyway, it just means tape 🙂.
* Q: **Wait, did you say pseudo-stereo?**<br/>
  A: Yes, pseudo-stereo. Enable it via `SETSMART -3E` or `SETAUDIO /s`.
  (The first time I enabled this, I heard a buzz in the left channel, and no cartridge sounds. Luckily, hasn't happened since.)
  All internal (PSG, SCC, FM-PAC) sounds go to the right channel, cartridge-generated sounds (e.g. Music Module, MoonSound) go to the left.
  I tested it with a Toshiba HX-MU900 MSX-AUDIO cartridge and the demo Dawn of Time.
  Not just because that's a great demo, but also because it's kind enough to tell me both MSX-MUSIC & MSX-AUDIO are detected, and use both!
  And indeed, on the left I hear (cartridge slot 1+2) MSX-AUDIO sounds, and on the right the internal sounds, i.e., FM-PAC/MSX-MUSIC.<br/>
  A thing to note is that the volume controls _only_ affect the internal sounds! The cartridge sounds will always be at their loudest.
  If you want to hear the internal sounds louder, you'll need an external amplifier with a balance function.<br/>
* Q: **How does the tape interface work?**<br/>
  A: For the SX1, 8bits4ever advertises: '3.5mm jack stereo audio output. Switchable tape input.'
  Strange as it may sound in hindsight, I assumed that meant: "_no_ tape __output__ supported."
  But, `CSAVE` or `SAVE("CAS:...")` actually just works!
  (As long you don't use a Turbo-R SD-BIOS. The MSX Turbo-R standard removed the cassette port. Yes, I made this mistake 🙂.)  
  All the good old beeping sounds come through the red/right channel -
  if and only if you have tape mode enabled, e.g. by pressing Scroll Lock.
  Otherwise, no audio is produced.
  To my surprise, input is on the _same_ channel.
  It might be logical to have in & out on separate (mono) lines.
  Like this [DIN8-to-datasette cable](https://www.msx.org/wiki/Data_Recorder_connector).
  But then again - this way, you can split the audio cable: left goes to speaker, and right to tape in&out.
  Just be sure to _NOT_ combine a split audio cable and tape mode with pseudo-stereo; then you'll only hear audio from physical cartridges.
  BTW, this 'kludge' might be exactly why the [SX|2](https://www.8bits4ever.net/product-page/sx2-msx-fpga) has a separate audio connector for tape!<br/>
  <br/>
  As for tape input, the 3 ways to read a program from tape on an MSX are:
     ```
     BLOAD"CAS:",r # binary
     CLOAD         # BASIC
     RUN"CAS:"     # ASCII BASIC
     ```
  MRC says: "when reading cassette, the baud rate is automatically determined."
  Well, I could not get a 2400baud signal recognized.
  1200baud worked fine.
  To get really old school, use a real data recorder.
  I took the easy route: connect line out from a laptop to MSX++, and play an audio recording (optionally using `cas2wav`).
* Q: **How to halt a program?**<br/>
  A: Using 'host' keyboard key markings, that is:<br/>
  \- BASIC: lCtrl-End<br/>
  \- MSX-DOS: lCtrl-C<br/>
  Note that the Pause/Break key invokes the Pause/blackout function. You cannot use it to stop a BASIC program!
* Q: **What is 'red mode'/LED 0?**<br/>
  A: Seems to refer to LED 9 (rightmost on my SX1). Actually, all LEDs are blue. No red LEDs - except on the ESP8266 Wi-Fi module.
  I'm assuming one of the other MSX++ devices has red LEDs?
* Q: **I like to work in the dark. How to disable all device LEDs?**<br/>
  A: `SETSMART -22` ("Set Lights Mode ON + Red Led OFF") will turn _off_ all 9 blue LEDs, but - the Wi-Fi light stays on...<br/>
  I'm assuming "Lights Mode" means that LEDs can be controlled by the user - so "Lights Mode ON" does not imply they are lit up ;)<br/>
  On disk access, LED 1 will still blink.
  `SETSMART -21` (default) shows [LEDs as documented](dipswitches-keys-and-charsets#dip-switches--status-leds).<br/>
  `SETSMART -23` lights just LED 9 (rightmost).
  Interestingly, that LED goes _off_ (and all others stay off!) for a second when modifying volumes (F9-F11, PgUp/Dn)!<br/>
  In BASIC the LEDs can be controlled as follows:
     ```
     OUT &H40,&HD4    REM enable SMART switched I/O device
     PRINT(INP(&H40)) REM expect 43 (&H2B; inverse of &HD4) to verify that SMART device is enabled
     OUT &H41,&H22    REM SETSMART command
     OUT &H44,255     REM LEDs 1-8 off; "red LED 0" (LED 9) remains as-is
     OUT &H44,126     REM LEDs 1&8 on; each bit that is 0 will switch a LED on, and vice versa (inverse logic)
     PRINT(BIN$(INP(&H48) AND &H18))  REM bit 3: lights mode, bit 4: 'red mode' 
     ```
  See also `samples\lights.asc` in the OCM-Extra Pack
* Q: **Can I enable International, Russian or other MSX keyboard (key matrix) layouts?**<br/>
  A: Alas, no. [Read on for some background on that](dipswitches-keys-and-charsets#keyboards-keyboards).
* Q: **What do the following SD-BIOS variants codes mean: k33, k34, k38-wifi, n34, n38-wifi?**<br/>
  A: SD-BIOS that is compatible with KdL firmware version 3.3, 3.4+, 3.8+, with either \[n]extor or \[k]dl's megasdhc.
     wifi speaks for itself, right? 🙂 
* Q: **What happens when running NYYRIKKI's 512x512 demo?**<br/>
  A: This [demo is described at MRC](https://www.msx.org/forum/development/msx-development/here-you-can-see-all-msx2-vram-your-screen).
  Shows all 128KiB VRAM in SCREEN7 (normally 512x212), interlaced (512x424) and using a vsync trick to (on 'forgiving' CRTs!) go to 512x512.<br/>
  Part of the trick is switching to 50Hz, which results in 625 maximum lines on a CRT, versus 525 for NTSC/60Hz.
  Not all of these are usable from an MSX due to vertical blanking, making 60Hz not enough to show 512 lines.<br/>
  Second part of the trick is to extend vertical blanking as far as possible, which makes the bottom part of the image roll over to the top!<br/>
  On my SX1 with CRT via VGA, I think I see the whole picture, with a small border on top and (about twice as large) at the bottom.
  Interlacing is visible (at 25fps) but not uncomfortable.<br/>
  The picture used is a bit awkward to assess whether _all_ lines are shown - and where on the screen.
  However, it looks like the bottom line of the picture (just 1 line) seems to be shown at the top.
  A bit peculiar is the very last line on screen: it blacks out (tears) about halfway.
  OpenMSX shows a lot less; top part is not shown.<br/>
  On the whole, the SX1 does a very good job of showing all these pixels!
* Q: **What happens when switching to 50Hz?**<br/>
  A: In BASIC, `VDP(10)=VDP(10)XOR2` will switch between modes.<br/>
  COMMAND 2.4 accepts `HERTZ 50`/`HERTZ 60`.<br/>
  In DOS on an MSX++, `SETSMART -D2` also works, but the above on _all_ MSX2 (and up) models.<br/>
  With regular VGA, I see a short blackout, after which my LCD shows a wider image.<br/>
  Diagnostics say: 720x576p 31.4kHz 50Hz vs. 640x480 31.4kHz 60Hz
* Q: **How to switch the CPU to turbo mode?**<br/>
  A: Use F12 or `CPUSPEED.COM` (SDBIOS tool) to switch between CPU speed settings.
  Also, [HRA's CHGCPU tool](https://github.com/hra1129/msx_tools/tree/main/chgcpu) supports switching between Z80 standard and turbo modes (`/0` and `/3`).
  LEDs 8&9 respond to this tool as well.
* Q: **How fast is the CPU in turbo mode?**<br/>
  A: `BENCHMRK\POWER.COM` measures the CPU against the standard 3.57MHz Z80.
  Outcomes: 88% (!) at 3.58MHz, 138% at 5.37MHz (had expected 150%), 235% at 8.06MHz (that's _more_ than expected).
  See [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip) to get this tool.
* Q: **What does FPGA and PLD mean?**<br/>
  A: <br/>
  * Field Programmable Gate Array - basically a chip that can be reprogrammed
  * Programmable Logic Device - a more advanced FPGA
* Q: **Does SX1 (or any other MSX++ device) have persistent RTC (CMOS) and/or SRAM (either FM-PAC-like or Panasonic A1-like)?**<br/>
  A: No, according to [this MRC discussion](https://www.msx.org/forum/msx-talk/revival/ocm-questions-and-answers?page=17) (page 17 and onwards).
  For the missing CMOS, there [is an alternative](Howtos#how-to-save-rtc-data).
* Q: **Given the former question, why does the SX1 say it has 32MiB SRAM on board?**<br/>
  A: It does, but [SRAM](https://en.wikipedia.org/wiki/Static_random-access_memory) does not retain its data after power is off.
  I never realized, but also the [FM-PAC](https://www.msx.org/wiki/Panasoft_SW-M004) contains a battery.
  When it is empty, the SRAM data is lost.
  I always thought it meant Save RAM. Never too old to learn something!
* Q: **How to boot with current date & time - given that the MSX++ devices have no Real Time Clock (RTC)?**<br/>
  A: Either [setup ESP8266 Wi-Fi](Howtos#how-to-enable-wi-fi) - which can retrieve date&time via SNTP at boot or using `SNTP.COM`, 
     or buy a [Toshiba FlashAir SD card](https://mattshub.com/blogs/blog/flashair-sd-card) 
     which is an [SD card with Wi-Fi](https://en.wikipedia.org/wiki/SD_card#Vendor_enhancements).<br/>
     Although AFAIK this only applies to the original OneChipMSX, and the Zemmix Neo. 
     All other MSX++-compatible devices have a micro-SD card slot - and FlashAir is only available as full size SD card.
     See [OCM-PLD msxtools](tools#ocm-pld-msxtools) for some information.
* Q: **Can the FM-PAC ROM program be invoked with `_FMPAC`?**<br/>
  A: No. That is specific to the PanaSoft SW-M004 FMPAC. If you include your ROM dump in a custom SD-BIOS, it would.   
  _Does_ work on openMSX `Boosted_MSX2_EN`, for example.
* Q: **Is it possible to dump the SDBIOS or EPBIOS?**<br/>
  A: Yes. Use `SAVEROM.COM <file> /S` - part of the SD-BIOS utils.<br/>
  Dump all roms using the [MSX++ slot layout](slot-layout#msx-bios-rom-layout).
  MegaSDHC/Nextor need to be dumped with the ASCII 8K mapper, blocks 0-F.
  The others can be dumped with Normal mode; no mapper is involved.<br/>
  I was able to read back all memory-accessible ROMs and match the SHA1 sums.
  Except MegaSDHC - my SX1 rev 6.5 might have a version older than what is part of the SDBIOS Pack.<br/>
  I haven't yet managed to dump the (I/O-accessed) JIS1 & 2 ROMs;
  `KANJIROM.BAS`, part of [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip) fails with 'Open err:'
* Q: **How to safely 'inspect' cartridge ROM contents?**<br/>
  A: Didn't try myself, but this should work: 
  * set dip switch 4 to ON (disables physical cartridge slot 1)
  * insert cartridge in slot 1/A (top)
  * boot to MSX-DOS/Nextor; cartridge will be ignored
  * run `SETSMART -0D` (enables physical cartridge slot 1)
  * run `SAVEROM.COM <file>` and select slot 1
* Q: **Does MSX++ support PCM output?**<br/>
  A: Yes! That is, my SX1 implements the Turbo-R PCM.<br/>
  See [OCM-PLD pack msxtools](tools#ocm-pld-msxtools) - just run `AROID.BAT`.<br/>
  I kinda was expecting it to support Covox/SIMPL since we don't have a physical printer port.
  Alas, `MPCM <file> /P` stays silent.<br/>
  Then again, I was pleasantly surprised that this is implemented; it's not documented.
  Volume can be set using master volume (PgUp/Dn).
* Q: **Can you boot natively to MSX-DOS1?**<br/>
  A: Yes. Start by formatting a partition as FAT12, since MSX-DOS1 only supports FAT12.<br/>
     That can be done in Nextor Disk BASIC (not sure how to do this in EPBIOS) using `_FDISK` 
     and then creating a partition of max. 32MiB; FAT12 is then automatically selected.<br/>
     (not sure how to do this on Windows; Linux cmdline example: `sudo mkfs.fat -F 12 -n somelabel /dev/mmcblk0p1`)<br/>
     Make sure to set the 'active' (boot) flag for this partition.<br/>
     Then optionally copy an SD-BIOS `OCM-BIOS.DAT` file as the first file. 
     I had to apply, on Windows, the same fiddling as `make-sdb.cmd` due to hidden directory `System Volume Information`:

          set DEST=D:
          set SDBIOSTEMP="%DEST%\System Volume Information"
          set SDBIOSFN=OCM-BIOS.DAT
          rd /S /Q %SDBIOSTEMP% >nul 2>nul&rem.>%SDBIOSTEMP%
          echo Starting EPBIOS is safer if you don't delete me^^!>>%SDBIOSTEMP%
          if exist %SDBIOSFN% copy /Y %SDBIOSFN% %SDBIOSTEMP%
          if exist %SDBIOSTEMP% ren %SDBIOSTEMP% %SDBIOSFN%
     Copy `COMMAND.COM` and `MSXDOS.SYS` to the new partition.<br/>
     Insert the μSD card and boot your MSX++ device.
     The MSX-DOS1 prompt will appear.<br/>
     This works on both MegaSDHC and Nextor DOS.<br/>
     Note:
     * What did _not_ work for me is going, from the DOS prompt, to `BASIC` and then back to MSX-DOS1 using `_SYSTEM`; 
       it just brought me back to BASIC.
     * What also did not work, was adding `NEXTOR.SYS` and `COMMAND2.COM` and then trying to 
       [boot to DOS1](https://github.com/Konamiman/Nextor/blob/v2.1/docs/Nextor%202.1%20Getting%20Started%20Guide.md#5-booting-in-msx-dos-1-mode) 
       by holding "1" while booting. That ends in BASIC (and, again, `_SYSTEM` has no effect).
     * Alternative 1: Nextor `EMUFILE` (or SofaRunIt) using a `.DSK` image with `COMMAND.COM` and `MSXDOS.SYS` - runs MSX-DOS1 but with some intermediate steps
     * Alternative 2: Nextor `MAPDRV` combined with `MAPPER.COM` (or `MAP.COM`) - runs DOS2.x but in a mode more compatible with programs expecting MSX-DOS 1
* Q: **How to access other partitions?**<br/>
  A: That depends on the Disk ROM:
     * For Nextor, that is [documented in their getting started guide](https://github.com/Konamiman/Nextor/blob/v2.1/docs/Nextor%202.1%20Getting%20Started%20Guide.md#4-mapping-partitions-and-changing-the-boot-partition).<br/>
       What worked for me: `MAPDRV B: 3 1 0` to map partition 3 (don't for get the ':'!).<br/>
       Others recommend "3-2" (the slot where the Nextor ROM is mapped) instead of "0" - 
       with "0": _"the device is assumed to be controlled by the kernel on the same slot of the currently mapped device"_.<br/>
     * For MegaSDHC: no clue... Some say it _should_ work automatically. But it might simply be unsupported at the moment.
* Q: **Is there a way to show all current settings?**<br/>
  A: Run the BASIC program in the OCM-EXTRA Pack `samples\ocmstat.asc`.
     It shows many settings of your MSX++.<br/>
     ... and will run through all SMART commands from 00 through FF. That has some interesting effects!<br/>
     `vhzstat.asc` and `firminfo.asc` in the same location show some other settings.
* Q: **How much RAM is available?**<br/>
  A: Default, 2MiB in slot 3-0.<br/>
     Set dipswitch 7 to ON before booting to get 4MiB RAM - the maximum that fits in an MSX memory mapper; 256 pages of 16KiB.
     It can also be enabled after a soft reset.<br/>
     Note: TurboR with 4MiB only works with Nextor; not MegaSDHC. This might be the reason that 4MiB is not the default.<br/>
     * Since OCM-PLD 3.9.1, it is possible to enable a 4MiB "Extra-Mapper" which will appear in slot 0-1.
       This requires minimum 16MiB of SDRAM.
       I don't know which machines have what amount of SDRAM.
       At least OneChipMSX, SX1 and SX-1mini+ all have 32MiB.
       The SDRAM size can be read from Dynamic Port 4B bit3+4 (when `INP(&H44)` returns 0) -
       0=8MiB, 1=16MiB, 2=32MiB.<br/>
       Not all of that SDRAM is accessible to your MSX; see [MSX++ SD-RAM layout](slot-layout.md#msx-sdram-layout) for more information.<br/>
     * Note: When Extra-Mapper 4096kB is enabled, some software crashes, e.g., Micro Music v3.1.<br/>
     * Use the following commands to select a different RAM size available inside your MSX:
       * `SETSMART -56FC` or `GETRESET /2`: 2048KiB
       * `SETSMART -56FE` or `GETRESET /4`: 4096KiB
       * `SETSMART -57FC` or `GETRESET /6`: 2048+4096KiB = 6MiB (OCM-PLD 3.9.1+ and SDRAM>16MiB)
       * `SETSMART -57FE` or `GETRESET /8`: 4096+4096KiB = 8MiB (OCM-PLD 3.9.1+ and SDRAM>16MiB)
     * Be aware that you need special software, like `MEMMAN`, to use all that memory, divided over two mappers.
* Q: **Any reason the VRAM isn't extended to 192KiB?**<br/>
  A: First, a little explanation.<br/>
     The MSX2/2+ VDPs (V9938 & V9958) do support an additional 64KiB on top of the standard 128KiB.
     But only for a few features.
     For example, SCREEN 7 & 8 cannot show the data in the extra pages.<br/>
     There is _some_ software that uses it, as discussed on MRC:
     [1](https://www.msx.org/forum/development/msx-development/256kb-vram)
     and [2](https://www.msx.org/forum/msx-talk/hardware/192kb-vram-what).
     So there is not much use to map an additional 64KiB.<br/>
     In stead, the developers of MSX++ mapped a whopping 1MiB of VRAM!
     Using switch I/O port 0x4D, both halves of the 128KiB VRAM can be mapped to one of the 16 pages of 64KiB each.<br/>
     Run the BASIC program in the OCM-EXTRA Pack `samples\vram1024\vramtest.asc` for a demo.<br/>
     `lumshock.asc` in the same location shows how to use this for smooth 16-frame full page animation in SCREEN 12.<br/>
     Note that any software using this would _only_ run correctly on an MSX++; not even the openMSX emulator supports this.
* Q: **Where to find more detailed information?**<br/>
  A: Check OCM-PLD Pack `history.txt` or one of the many other textfiles in the Packs.
