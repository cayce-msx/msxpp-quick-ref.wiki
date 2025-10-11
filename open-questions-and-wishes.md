## Open questions
Please tell me if you have more info about these questions!

* Q: **Why does the VGA-to-SCART cable require external (9V or 5V) power?**<br/>
  A: Maybe [SCART pin 8 or 16](https://en.wikipedia.org/wiki/SCART#Blanking_and_switching) for blanking or switching?
  VGA pin 9 carries 5v; isn't that enough? The cable/pin layout is not documented.
* Q: **How to use `romdump/kanjirom.bas` (from [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip))
  to fetch JIS1&2 ROMs?**<br/>
  A: ?? All my attempts fail with `Open err:Open err:Open err:Open err:Open err:etc`.
     Works fine in openMSX Boosted_MSX2+_JP; results in a 256KiB file `kanji.rom`.
* Q: **What subset of Turbo-R MSX-MIDI is supported by ports E8-E9h - and why doesn't `_MDR` work?**<br/>
  A: ??
* Q: **Why is 2MiB RAM the default (or even selectable at all; why not 4MiB always)?**<br/>
  A: Might be related to MegaSDHC & Turbo-R?? Or more incompatibility reasons?
* Q: **What is required to gain full Turbo-R compatibility?**<br/>
  A: After MSX3 is released (and when will that be, we all ask?!), and with it a full FPGA implementation of R800, OCM-PLD might benefit from that.
     An issue seems to be incomplete documentation of the S1990 controller.
     Also, Turbo-R DRAM mode may require a new PCB.
     Note that Turbo-R support won't be possible on Cyclone I devices like OCM and SX1 - 
     already some R800 instructions are scrapped because of FPGA LE (Logic Element) shortage: 
     _"Most of the features of the MSX turboR have not yet been developed and are for testing purposes only. 
      The MULU opcodes and System Timer (S1990) are no longer available on the 1st Gen machines due to the space limit reached."_ (history.txt, v3.9.1 [2022.09.24])<br/>
     But also: _"The main intent of this release is to open the road for OCM to evolve in a MSX turboR machine and which is why
     I deliberately avoided the addition of less-used new components (ESE-RAMdisk, RS-232 and MOUSE PS/2 adapter)."_ (same file, v3.4 [2017.09.18])
     Note that a mouse PS/2 adapter _has_ been realised in SM-X/SX2 by now (7 years later).
* Q: **What is the history of MegaSD?**<br/>
  A: A few things are already touched upon elsewhere in this quick ref.
     * See, e.g., at Q&A: "System ROM set of the original OneChipMSX" and [MegaSD vs Nextor](MegaSD%20vs.%20Nextor.md)
     * It's a patch of Turbo-R FS-A1GT's MSX-DOS2.31 (1991),
       first by ESE Artists' Factory for their Mega-SCSI (1999)
       and later extended by [OKEI for FAT16](https://web.archive.org/web/20240127155206/http://www.ucatv.ne.jp/~kmizuo/) (2006),
       then by [Yuukun for 4GiB support](https://miyako-asablo-jp.translate.goog/blog/2017/02/20/8370696?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-US&_x_tr_pto=wapp) (2017).
       * The latter version is also known as 'MegaSDHC', matching the name of the [SDHC format](https://en.wikipedia.org/wiki/SD_card#SDHC) which increases max SD card size from 2GiB to 32GiB. MegaSDHC only supports up to 4GiB.
       * Note that SDHC was defined in 2006 already
     * MegaSD supports just one FAT16 partition, which must also be the first partition.
       FAT16 supports max 4GiB per partition; matches with the ~4GiB max size of SD cards available in 2006.
       (Although only 2GiB was accessible using MegaSD until 2017.) 
       Apparently, in the 2017 SDHC patch, supporting multiple partitions was not implemented. 
     * MegaSD supports _"a subset of [MegaSCSI](https://konamiman.com/msx/megascsi/meguide.txt)"_ - but what subset?
     * Potential source code, in Konamiman's github repo for Nextor:
       * [SD3a](https://github.com/Konamiman/Nextor/blob/v2.1/source/kernel/megasdrom/SD3a.ASM), [translated](https://github-com.translate.goog/Konamiman/Nextor/blob/v2.1/source/kernel/megasdrom/SD3a.ASM?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-US&_x_tr_pto=wapp) -
         is that the original source code, or a derivative, of MegaSD? I'm not sure where the '3a' comes from. It could also be an annotated decompile, given labels like [`CEFD_3`](https://github.com/Konamiman/Nextor/blob/v2.1/source/kernel/megasdrom/SD3a.ASM#L151)...
       * [ESE-16J](https://github.com/Konamiman/Nextor/blob/v2.1/source/kernel/ocmsxrom/ESE-16J.ASM), [translated](https://github-com.translate.goog/Konamiman/Nextor/blob/v2.1/source/kernel/ocmsxrom/ESE-16J.ASM?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-US&_x_tr_pto=wapp) - is that an annotated decompile, or original source code, and from whom / which version? What's the significance of "16J"?
     * There is also a relation to [MegaFlashROM SCC+ SD](https://www.msx.org/wiki/MSX_Cartridge_Shop_MegaFlashROM_SCC%2B_SD) - which now uses Nextor exclusively.
       The relation _might_ be purely the hardware interface; that's unclear to me.
     * That's all I know. Any further info is appreciated!

## Questions that probably won't get a full answer
* Q: **Is OCM/MSX++ safe from the "PSG direction" issue that openMSX warns about?**<br/>
  A: Discussion at [MRC](https://www.msx.org/forum/msx-talk/hardware/ocmsx1-is-it-vulnerable-of-unsafe-psg-port-directions) didn't result in an answer
* Q: **Would it be possible/desirable to have machine definitions in openMSX for OneChipMSX, SX1Mini+, SX2, etc?**<br/>
  A: Discussed at [MRC](https://www.msx.org/forum/msx-talk/openmsx/emulating-zemmix-neo-with-openmsx) - not likely

## Wishes
Seeing all that's possible with MSX++, there's just a few things that would make it even better.

Some might be easy to accommodate in the OCM-PLD firmware, others require additional (costly) hardware or are on the verge of being ludicrous ;)

Hardware:
* HDMI, like the SM-X had
* USB keyboard, mouse & controllers
* USB-C power
* [printer port](https://www.msx.org/wiki/Printer_port) support as GPIO (9 digital out, 1 digital in)
* MIDI in/out connectors
* RS232 and/or USB connectors

Firmware:
* a (function) key to switch 50/60Hz
* ✔️ reset key combo, like Ctrl-Alt-Del - with variants for cold, warm and hard reset
  * solved: v3.9.2 adds [LCTRL+F12] to perform Warm Reset, and [LCTRL+SHIFT+F12] to perform Cold Reset!
* keyboard key (or key combo) to skip SD-BIOS at boot
* 192KiB VRAM
* mic in - we already have tape in, so should be possible...
* [printer port](https://www.msx.org/wiki/Printer_port) as built-in [Covox/SIMPL](https://www.msx.org/wiki/SIMPL/Covox)
* V9990 / Video9000
* full MIDI in/out compatibility with Music Module, FAC MIDI, MIDI Saurus & MSX-MIDI
* OPL3 and PSG2 volume control
* Music Module ADPCM

KdL has indicated these firmware wishes have low priority and/or wait on other activities:
* support ESE-RAMdisk (may be impossible; writing to SD/MMC and EPCS happens through A8 pages #40 and upwards)
* RS232
* Full Turbo-R support (HRA! is working on MSX3)
  * including R800 LED indicator, e.g., LEDs 8/9 ON/ON

BIOS ROMs:
* support Ansi104 keyboard mapping to MSX key matrices, e.g., International, with DEAD/accent key and proper mapping of characters ')', '\\' and '|'
  * OCM-PLD 3.9.2: documentation improved
* Wi-Fi improved & included by default

Tools:
* show & set audio volume (master + separate devices)
