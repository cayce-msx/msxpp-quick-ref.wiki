## Open questions
Please tell me if you have more info about these questions!

* Q: **Why does the VGA-to-SCART cable require external (9V or 5V) power?**<br/>
  A: Maybe [SCART pin 8 or 16](https://en.wikipedia.org/wiki/SCART#Blanking_and_switching) for blanking or switching?
  VGA pin 9 carries 5v; isn't that enough? The cable/pin layout is not documented.
* Q: **How to use `romdump/kanjirom.bas` (from [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip))
  to fetch JIS1&2 ROMs?**<br/>
  A: ?? All my attempts fail with `Open err:Open err:Open err:Open err:Open err:etc`.
     Works fine in openMSX Boosted_MSX2+_JP; results in a 256KiB file `kanji.rom`.
* Q: **Is it possible to skip loading SD-BIOS (using firmware 3.9)?**<br/>
  A: should be 2 clicks with reset key - but has no effect.
* Q: **What subset of Turbo-R MSX-MIDI is supported by port 0xE9 - and why doesn't `_MDR` work?**<br/>
  A: ??
* Q: **How to access other partitions using MegaSDHC?**<br/>
  A: Might not be supported?
  Discussed at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-is-it-vulnerable-of-unsafe-psg-port-directions#comment-445332)
* Q: **Is OCM/MSX++ safe from the "PSG direction" issue that openMSX warns about?**<br/>
  A: ?? Discussion at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-is-it-vulnerable-of-unsafe-psg-port-directions)
     didn't result in an answer
* Q: **Why is 2MiB RAM the default (or even selectable at all; why not 4MiB always)?**<br/>
  A: Might be related to MegaSDHC & Turbo-R?? Or more incompatibility reasons?
* Q: **How to enter ) or \\ & | using Western keymap?**<br/>
  A: ?? Pending question at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-how-to-enter-either-or-characters-using-fn-mod-western-layout)
* Q: **Why does dip-sw user manual, switch 4/slot-1 mention "Memo: the CMT toggle is [Scroll Lock] key (disabled by default)"?**<br/>
  A: ?? Pending question at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-possible-copy-paste-mishap-in-dip-sw-user-manual)
* Q: **How is the 32MiB SRAM used/mapped?**<br/>
  A: ?? Pending question at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-how-is-the-32mib-sram-usedmapped)
* Q: **Would it be possible/desirable to have machine definitions in openMSX for OneChipMSX, SX1Mini+, SX2, etc?**<br/>
  A: Discussed at [MRC](https://www.msx.org/forum/msx-talk/openmsx/emulating-zemmix-neo-with-openmsx) - not likely
* Q: **What is required to gain full Turbo-R compatibility?**<br/>
  A: ??. Note that this won't be possible on Cyclone I devices like OCM and SX1 - 
     already some R800 instructions are scrapped because of FPGA LE (Logic Element) shortage: 
     _"Most of the features of the MSX turboR have not yet been developed and are for testing purposes only. 
      The MULU opcodes and System Timer (S1990) are no longer available on the 1st Gen machines due to the space limit reached."_ (history.txt, v3.9.1 [2022.09.24])<br/>
     But also: _"The main intent of this release is to open the road for OCM to evolve in a MSX turboR machine and which is why
  I deliberately avoided the addition of less-used new components (ESE-RAMdisk, RS-232 and MOUSE PS/2 adapter)."_ (same file, v3.4 [2017.09.18])

## Wishes
Seeing all that's possible with MSX++, there's just a few things that would make it even better.

Some might be easy to accommodate in the OCM-PLD firmware, others require additional (costly) hardware or are on the verge of being ludicrous ;)

Hardware:
* HDMI
* USB keyboard, mouse & controllers
* USB-C power
* [printer port](https://www.msx.org/wiki/Printer_port) support as GPIO (9 digital out, 1 digital in)
* MIDI in/out connectors I/O-compatible with Music Module and/or MSX-MIDI

Firmware:
* a (function) key to switch 50/60Hz
* reset key combo, like Ctrl-Al-Del - with variants for cold, warm and hard reset
* boot key to skip SD-BIOS
* R800 LED indicator, e.g., LEDs 8/9 ON/ON
* 192KiB VRAM
* mic in - we already have tape in, so should be possible...
* [printer port](https://www.msx.org/wiki/Printer_port) as built-in [Covox/SIMPL](https://www.msx.org/wiki/SIMPL/Covox)
* V9990 / Video9000 (that will _certainly_ not be possible on Cyclone I FPGAs)
* Full Turbo-R support

BIOS ROMs:
* support other MSX key matrices, e.g., International, with DEAD/accent key and proper mapping of characters ')', '\\' and '|' for Ansi104 keyboards
* WiFi improved & included by default

Tools:
* set audio volume (master + separate devices)
* update [PARSET by Nestor Soriano aka Konamiman](https://www.konamiman.com/msx/megascsi/psetlist.lzh) to be compatible with MegaSDHC<br/>
  (for selecting other partitions then the first, using MegaSDHC)

### debugging
* [slot layout](slot-layout#msx-bios-rom-layout)
* [slot layout2](wiki/slot-layout#msx-bios-rom-layout)
* [slot layout3](../wiki/slot-layout#msx-bios-rom-layout)
* [slot layout4](wiki/slot-layout)
* [slot layout5](slot-layout)
