## MegaSD vs. Nextor

A few notes about using MegaSD vs. Nextor:

* the terms 'ESE-MegaSD', 'MegaSD' and 'MegaSDHC' seem interchangeable
* `NEXTOR.SYS` can be used as drop-in replacement for `MSXDOS2.SYS` - even _without_ the Nextor kernel, i.e., **with MegaSD**.
* (ESE-)MegaSD is based on ESE-MegaSCSI but supports only a part of the original ESE-MegaSCSI commands, 
  which causes these (and maybe other) limitations:
  * ESE-RAMDISK is not implemented
  * `ESET.COM` cannot handle MegaSDHC kernel partitions
* The ESE MEGA-SCSI tools (see OCM-SDBIOS Pack) only work with MegaSD; not with Nextor:
  * `MGLOAD.COM`, `ESET.COM`, `EP.COM`
* Nextor is not MegaSCSI compatible. It does have these (and other) advantages compared to MegaSD:
  * faster FAT16 support
  * compatible with 4096KiB RAM on Turbo-R
