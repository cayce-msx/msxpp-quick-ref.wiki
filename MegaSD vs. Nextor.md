## MegaSD vs. Nextor

A few notes about using MegaSD vs. Nextor:

* the terms 'ESE-MegaSD', 'MegaSD' and 'MegaSDHC' seem interchangeable
* `NEXTOR.SYS` can be used as drop-in replacement for `MSXDOS2.SYS` - even _without_ the Nextor kernel, i.e., **with MegaSD**.
* (ESE-)MegaSD is based on ESE-MegaSCSI but supports only a part of the original ESE-MegaSCSI commands, 
  which causes these (and maybe other) limitations:
  * ESE-RAMDISK is not implemented - `ESET.COM` [A]uto setup (`A: ESE-RAMDISK`) will fail; drive A: will be unavailable
  * `ESET.COM` cannot handle MegaSDHC kernel partitions
  * `ESET.COM` expert options [M]emory, [D]OS, [V]FD, [P]rimary (DOS) partition and [E]xt(ended) partition don't function -
    which means only [C]hoose kernel, [S]CSI and [K]ey settings work
* `ESET.COM` identifies MegaSD as kernel 0, `#8B M2 MEGA-SCSI v2.15` at initiator ID7
* The ESE MEGA-SCSI tools (see OCM-SDBIOS Pack) only work with MegaSD; not with Nextor:
  * `MGLOAD.COM`, `ESET.COM`, `EP.COM`
* Nextor is not MegaSCSI compatible. It does have these (and other) advantages compared to MegaSD:
  * faster FAT16 support
  * compatible with 4096KiB RAM on Turbo-R
* The MegaSD kernel can boot with one (A:) or two (A: and B:) drives.
  * one is the default
  * drive B: can be [added dynamically using `ESET.com`](Howtos.md#mega-scsi-tools)
  * or it can be hardwired into SD-BIOS using Disk-ROM choice _"MegaSDHC FAT16X Double SD-slot"_<br/>
    (that option got me puzzled. 
    It seems it has nothing to do with a 'Double SD-slot' or anything, but rather with two MSX drives at boot - A: and B:. 
    And even in this mode, just a single partition is mapped to drive A:. 
    Drive B: is empty unless `EP.COM` is used to map a floppy disk image into it.
    Mapping an SD-card partition onto drive B: seems unsupported - use Nextor if you need to access multiple partitions.)
