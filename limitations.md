## Limitations

### Not-emulated features
MSX++ emulates an MSX2+ that mostly resembles the [FS-A1WSX](https://www.msx.org/wiki/Panasonic_FS-A1WSX).
You might miss a few features when comparing with that device.

* Centronics printer port
* RenShaTurbo autofire - _is_ present on SM-X/SX-2
* A1 firmware, hardware switch & `_MENU` command - Cockpit, Word Processor & MSX-JE
* 16 or 32KiB SRAM - might only be used by A1 firmware?
* RTC and other settings saved to CMOS - see `RTCSAVE.COM` for an alternative

And for Turbo-R:
* MIDI in/out
    * MSX++'s MIDI out on joy2 (Called [JoyMIDI](https://www.msx.org/wiki/Category:MIDI_Interfaces) on MRC)
      is not compatible with Turbo-R [MSX-MIDI](https://www.msx.org/wiki/MSX-MIDI_BASIC).
    * port 0xE9 seems implemented, but not documented - and not sure what it actually does.
* microphone
* R800 LED / indicator


### Comparison to openMSX Boosted_MSX2+
Listing all special features the one has, but not the other.

** = SM-X/SX-2 _does_ have it<br/>
*** = SM-X/SX-2 has it partially

| SX1 with MSX2+ firmware & BIOS  | Boosted_MSX2+          |
|---------------------------------|------------------------|
| Physical device!                | RenShaTurbo **         |
| Wi-Fi                           | 192KiB VRAM            |
| 4(+2/4) MiB RAM Mapper          | Second PSG **          |
| MicroSD Card with (Nextor) DOS2 | Printer port           |
| 9 status LEDs ***               | RTC saved to CMOS      |
| 8 dip switches                  | MSX-AUDIO ***          |
| Pause, execute and cancel keys  | MusicModuleMIDI        |
| Volume per audio device         | MoonSound OPL4 ***     |
| TurboR PCM out                  | V9990 / Video9000      |
| 1MiB VRAM                       | Floppy disk drive      |
| MSX-MIDI out                    | A1 firmware incl. SRAM |
|                                 | Matsushita device (?)  |
