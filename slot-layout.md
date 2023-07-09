## MSX++ BIOS ROM layout
The 512KiB SD-BIOS can be tailored with a few choices:
* MegaSDHC or Nextor DOS
* MSX1, MSX2, MSX2+ or Turbo-R compatible, as well as C-BIOS or custom Main/Sub-ROM
  * note: Windows `make-sdb.cmd` only supports MSX2+ and Turbo-R   
* charset/font: Yen, Backslash or Western
* [X-Basic a.k.a. Basic Kun (BASIC'n?) plus v2.0 or turbo v2.1](https://www.msx.org/wiki/Category:X-BASIC)
* optional ESP-8266 Wi-Fi driver
* boot logo: regular MSX, MSX++, SX-1, etc. (n/a for Turbo-R) - contained in the Kanji ROM

This is how SD-BIOS blocks map to the MSX++:<br/>
(subslot mentioned far left; location in SD-BIOS file far right)

```
---^| MSX-BIOS Configuration (OCM-PLD v3.4 or later) ^|------------------------
3-2 (4000h)  128kB  MEGASDHC.ROM* + NULL64KB.ROM / NEXTOR  .ROM   blocks 01-08  accessed via mapper
0-0 (0000h)   32kB  MSX2P   .ROM* / MSXTR   .ROM                  blocks 09-10
3-3 (4000h)   16kB  XBASIC2 .ROM  / XBASIC21.ROM*                 block  11
0-2 (4000h)   16kB  MSX2PMUS.ROM* / MSXTRMUS.ROM                  block  12
3-1 (0000h)   16kB  MSX2PEXT.ROM* / MSXTREXT.ROM                  block  13
3-1 (4000h)   32kB  MSXKANJI.ROM*                                 blocks 14-15
0-3 (4000h)   16kB  FREE16KB.ROM* / MSXTROPT.ROM / ESP8266 .ROM   block  16
I/O          128kB  JIS1    .ROM*                                 blocks 17-24
I/O          128kB  JIS2    .ROM*                        (512kB)  blocks 25-32
```

A * marks ROMs included in EP-BIOS.

The resulting MSX slot/subslot layout is the following:
```
pg 0-0  0-1  0-2 0-3    1   2   3-0 3-1  3-2 3-3
  |----|----|---|----| |-| |-| |---|----|---|---|
3 |    |RAM*|   |    | | | | | |RAM|    |   |   |
2 |    |RAM*|   |    | | | | | |RAM|Kan |Dsk|   |
1 |BASC|RAM*|FM |WiFi| | | | | |RAM|Kan |Dsk|Kun|
0 |BIOS|RAM*|   |    | | | | | |RAM| 2+ |   |   |
  |----|----|---|----| |-| |-| |---|----|---|---|
mapper |4MiB                   |2/4MiB  |A8 |   |   
       |256p.                  |128/256p|16p|   |   
```

EP-BIOS is the same, except the ESP8266 Wi-Fi ROM; that's not present.

Since OCM-PLD 3.9.1, it is possible to enable a 4MiB "Extra-Mapper" which will appear in slot 0-1.

Note that slot 0 can instead be set to unexpanded using `SETSMART -F9` since OCM-PLD v3.5.
This will be effective after reboot.
It makes the Wi-Fi ROM inaccessible; Kanji is replaced by FM, i.e., MSX-MUSIC.
Can be useful to run some old games.

C-BIOS layout:
```
pg   0      1   2   3-0  3-1  3-2 3-3
  |------| |-| |-| |----|----|---|---|
3 |      | | | | | |RAM |    |   |   |
2 |(logo)| | | | | |RAM |free|Dsk|   |
1 |BASIC | | | | | |RAM | FM |Dsk|Kun|
0 |BIOS  | | | | | |RAM | 2+ |   |   |
  |------| |-| |-| |----|----|---|---|
mapper             |2MiB|    |A8 |   |   
                   |128p|    |16p|   |   
```

