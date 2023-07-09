## Open questions
Please tell me if you have more info about these questions!

* Q: **Why does the VGA-to-SCART cable require external (9V or 5V) power?**<br/>
  A: Maybe [SCART pin 8 or 16](https://en.wikipedia.org/wiki/SCART#Blanking_and_switching) for blanking or switching?
  VGA pin 9 carries 5v; isn't that enough? The cable/pin layout is not documented.
* Q: **How to use `romdump/kanjirom.bas` (from [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip))
  to fetch JIS1&2 ROMs?**<br/>
  A: ?? All my attempts fail with `Open err:Open err:Open err:Open err:Open err:etc`
* Q: **Is it possible to skip loading SD-BIOS (using firmware 3.9)?**<br/>
  A: should be 2 clicks with reset key - but has no effect.
* Q: **What subset of Turbo-R MSX-MIDI is supported by port 0xE9 - and why doesn't `_MDR` work?**<br/>
  A: ??
* Q: **How to access other partitions using MegaSDHC?**<br/>
  A: ??
* Q: **is OCM/MSX++ safe from the "PSG direction" issue that openMSX warns about?**<br/>
  A: ??
* Q: **Why is 2MiB RAM the default (or even selectable at all; why not 4MiB always)?**<br/>
  A: Might be related to MegaSDHC & Turbo-R?? Or more incompatibility reasons?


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
* support other MSX key matrices, e.g., International, with DEAD/accent key and proper mapping of characters ')', '\\' and '|'
* R800 LED indicator, e.g., LEDs 8/9 ON/ON
* 192KiB VRAM
* mic in - we already have tape in, so should be possible...
* [printer port](https://www.msx.org/wiki/Printer_port) as built-in [Covox/SIMPL](https://www.msx.org/wiki/SIMPL/Covox)
* V9990 / Video9000 (that will _certainly_ not be possible on Cyclone I FPGAs)

Tools:
* set audio volume (master + separate devices)
* update [PARSET by Nestor Soriano aka Konamiman](https://www.konamiman.com/msx/megascsi/psetlist.lzh) to be compatible with MegaSDHC<br/>
  (for selecting other partitions then the first, using MegaSDHC)
