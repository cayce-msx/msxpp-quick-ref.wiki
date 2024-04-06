## DIP switches & status LEDs
LEDs are in reverse order of DIP switches. There's one extra (8 vs. 9) to show clock speed (3 states).

Bold = standard setting

All but RAM mapper size & microSD can be changed at runtime using keyboard.

| Switches | LED              | Name                          | Series    | Setting       | Key        | Meaning                                                                                                       |
|----------|------------------|-------------------------------|-----------|---------------|------------|---------------------------------------------------------------------------------------------------------------|
| 1        | 8/9 - OFF/OFF    | CPU Clock                     | Both      | **OFF**       | F12        | **3.58MHz**                                                                                                   |
|          | OFF/ON >> ON/OFF |                               |           | ON            |            | 4.10MHz to 8.06MHz (10.74MHz system bus) <br/>• _F12_: 3.58MHz >> 5.37MHz (Turbo Pana) >> Custom Speed        |
| 2 / 3    | 6/7              | Video Output                  | Both      | OFF / OFF     | (Shft-)    | Composite / S-Video: 15kHz 50Hz+60Hz interlaced                                                               |
|          |                  |                               |           | OFF / ON      | PrtScr     | RGB: 15kHz 50Hz+60Hz interlaced - requires VGA to SCART cable                                                 |
|          |                  |                               |           | **ON / OFF**  |            | **VGA Mode for LED TV/display**: 31kHz 50Hz+60Hz progressive (square pixels @60Hz)                            |
|          |                  |                               |           | ON / ON       |            | VGA+ (CRT, legacy, hardware scanlines on Zemmix Neo): 31kHz 50Hz+60Hz progressive                             |
| 4        | 5                | Cartridge Slot-1              | Cyclone I | **OFF**       | Shft-F12   | **Slot-1**                                                                                                    |
|          |                  |                               |           | ON            |            | 3.9.1 and earlier: ESE-MegaSCC+ 1024kB (shared with 2nd half of ESE-MegaSCC+/RAM Slot-2, when in 2048kB mode) | 
|          |                  |                               |           | ON            |            | 3.9.2 and later: ESE-MegaSCC+ 2048kB (shared with 2nd half of Slot-2, when in ASCII-16K 4096kB mode)          | 
| 4        | 5                | Cartridge Slot-1 & I/O Slot-3 | SM-X/SX-2 | see above     |            | see above - with the difference that slots 1 and 3 are enabled/disabled in tandem                             |
| 5 / 6    | 3/4              | Cartridge Slot-2              | Both      | **OFF / OFF** | Shft-ScrLk | **Slot-2**                                                                                                    |
|          |                  |                               |           | OFF / ON      |            | ESE-MegaRAM ASCII-8K 1024kB (2048kB since v3.9.2; upper half read-only)                                       |
|          |                  |                               |           | ON / OFF      |            | 3.9.1 and earlier: ESE-MegaSCC+ 2048kB                                                                        |
|          |                  |                               |           | ON / OFF      |            | 3.9.2 and later: ESE-MegaSCC+ 2048kB (shared with 2nd half of ASCII-8K 2048kB mode)                           |
|          |                  |                               |           | ON / ON       |            | ESE-MegaRAM ASCII-16K 2048kB (4096kB since v3.9.2; upper half read-only)                                      |
| 7        | 2 OFF            | Memory Mapper                 | Both      | **OFF**       | -          | **2048kB RAM**                                                                                                |
|          | 2 ON             |                               |           | ON            |            | 4096kB RAM                                                                                                    |
| 7        | 2 OFF            | EPBIOS                        | SM-X/SX-2 | **OFF**       | -          | **EP-BIOS 1**                                                                                                 |
|          | 2 ON             |                               |           | ON            |            | EP-BIOS 2                                                                                                     |
| 8        | 1 OFF            | MicroSD slot                  | Both      | OFF           | -          | Disabled (recommended when connecting external storage via cartridge)                                         |
|          | 1 flash on R/W   |                               |           | **ON**        |            | **Enabled** (default)                                                                                         |

Note: dipswitch 7 is shared; EP-BIOS 1 always selects 2048kB RAM and EP-BIOS 2 always selects 4096kB RAM.
This can be overridden by holding right-CTRL during boot; that will enable 4096kB RAM even when dipswitch 7 is OFF (thus EPBIOS 1 is loaded).

## Keyboard mapping
The DEAD/accents key found on International MSX key matrix (position r2b5) is only partially mapped:
pressing SHIFT+'-' is mapped to SHIFT-DEAD; SHIFT+Ft-'-' to SHIFT-CODE-DEAD.
So you can use it to type éë but not èê.
And this only in non-Japanese keyboard mode (which _is_ the default).

LEDs 2-9 show new volume briefly after changes, as a volume bar.
Note: the volume bar goes _right to left_ (volume 2 lights LEDs 8&9, etc).<br/>

| Key                                               | LED (only SX1mini+) | Series        | Function / MSX key                                                                               |
|---------------------------------------------------|---------------------|---------------|--------------------------------------------------------------------------------------------------|
| left-CTRL                                         |                     |               | CTRL                                                                                             |
| Home                                              |                     |               | CLS/HOME                                                                                         |
| End                                               |                     |               | STOP                                                                                             |
| Win                                               |                     |               | SPACE                                                                                            |
| F6 or left-ALT                                    |                     |               | GRAPH                                                                                            |
| F7 or Menu/App                                    | Num Lock            |               | KANA/Code/Country lock                                                                           |
| F8                                                |                     |               | SELECT                                                                                           |
| F9                                                | temp. volume bar    |               | PSG vol+                                                                                         |
| SHIFT + F9                                        | temp. volume bar    |               | PSG vol-                                                                                         |
| F10                                               | temp. volume bar    |               | SCC vol+                                                                                         |
| SHIFT + F10                                       | temp. volume bar    |               | SCC vol-                                                                                         |
| F11                                               | temp. volume bar    |               | FM vol+                                                                                          |
| SHIFT + F11                                       | temp. volume bar    |               | FM vol-                                                                                          |
| PAGE UP                                           | temp. volume bar    |               | vol+                                                                                             |
| PAGE DOWN                                         | temp. volume bar    |               | vol-                                                                                             |
| F12                                               |                     |               | Toggle CPU speed 3.58MHz > 5.37MHz > 8.06MHz (or custom)                                         |
| (SHIFT +) PRINTSCREEN                             |                     |               | Toggle CVBS/S-Video > SCART RGB 15kHz > VGA TV 31kHz > VGA+ CRT 31kHz                            |
| SCROLL LOCK                                       | Scroll Lock         | Cyclone I     | Toggle tape in/out on the red/right channel. Makes a 'tick' sound on any connected speakers.     |
| SCROLL LOCK                                       | Scroll Lock         | SM-X / SX-2   | Toggle OPL3                                                                                      |
| SHIFT + F12                                       |                     |               | Toggle slotmode of cartridge Slot-1: external > SCC+ 1M                                          |
| SHIFT + SCROLL LOCK                               | Scroll Lock! *      |               | Toggle slotmode of cartridge Slot-2: external > MegaRAM ASCII8 1M > SCC+ 2M > MegaRAM ASCII16 2M |
| right-CTRL                                        |                     |               | Turbo-R & FS-A1W(S)X 実行/Jikkou/Execute/Yes (right of space bar)                                  |
| right-ALT                                         |                     |               | Turbo-R & FS-A1W(S)X 取消/Torikeshi/Cancel/No (left of space bar)                                  |
| Pause / break                                     | all off exc. Wi-Fi  |               | Turbo-R & FS-A1*X Pause key (`firmware/details.txt` calls this "Blackout Mode")                  |
| CTRL + SHIFT + PGUP/DOWN                          |                     | SM-X / SX-2   | Autofire ON/OFF                                                                                  |     
| CTRL + PGUP/DOWN                                  |                     | SM-X / SX-2   | Autofire Speed                                                                                   |
| Pause / break                                     | main                | SM-X / SX-2   | Autofire Status LED - main LED blinks if Autofire is ON; off in Blackout Mode                    |
| left-CTRL + F12                                   |                     | OCM-PLD 3.9.2 | Warm Reset                                                                                       |
| left-CTRL + SHIFT + F12                           |                     | OCM-PLD 3.9.2 | Cold reset                                                                                       |
| Hard reset key - short click <1s                  |                     | OCM-PLD 3.9+  | Quick reset                                                                                      |
| Hard reset key - long click >1s                   |                     | OCM-PLD 3.9+  | Reload SDBIOS / EPBIOS                                                                           |
| Hard reset key - click during initial blinking ** |                     | OCM-PLD 3.9.0 | Cancel loading of SDBIOS; start EPBIOS instead                                                   |
| Hard reset key - 2 clicks                         |                     | OCM-PLD 3.9.1 | Cancel loading of SDBIOS; start EPBIOS instead                                                   |

*) pressing Shift-Scroll Lock, to flip through slot-2 modes on my USB keyboard (with Adder USB-to-PS/2 converter) actually enables the Scroll Lock LED!
This is a bit awkward, because MSX++ signals "CMT mode", i.e., tape input enabled, with that LED.
So in this case, the LED is on, but CMT mode is off.
Not sure if this works the same on all keyboards.

**) On OCM-PLD 3.9.0, to force loading of EPBIOS even though there is an SDBIOS on the inserted μSD card: 
first hard reset the machine by holding the reset button longer than a second.
Then wait until the leftmost LED (the MicroSD slot R/W indicator) starts flashing, and click the reset button again.
(A regular short click will do.)
The required timing is pretty precise, but it does work.
Good that this is made easier in version 3.9.1! 

## Startup keys
A few keys can be held at startup.
This will reconfigure the MSX++.
Note: this is supported since version 3.9.2.

| Key        | Version       | Function                                               |
|------------|---------------|--------------------------------------------------------|
| right-ALT  | OCM-PLD 3.9.2 | set Slot0 in Primary mode (to boot C-BIOS)             |
| right-CTRL | OCM-PLD 3.9.2 | enable Extra-Mapper 4096KB (to boot EPBIOS1 with 4MiB) |

## Keyboards, keyboards
So, you thought because you can tailor the OCM-PLD firmware to a few keyboard types (BR, ES, FR, IT, US, JP),
the MSX keyboard would synchronise with that? Well, at least I did ;)

(With 'synchronising' I mean: BIOS address &H002C would flip from 0 to 1 through 6,
and the key matrix would be interpreted as, e.g., International or Spanish / Argentinian.)

Alas, no, the firmware keyboard type only has an effect on how the PS/2 key presses are interpreted.
With `SETSMART -15` (Set Japanese Keyboard Layout) / `SETSMART -16` (Set Non-Japanese Keyboard Layout - which is the default) -
or more conveniently with `KEYBOARD.COM /J` respectively `KEYBOARD.COM /N` - you can switch between key press translation modes:
* [Japanese](https://kbdlayout.info/kbd106): make it appear like you're typing on a Japanese keyboard
    * For example, when (on my [US-International Ansi104](https://kbdlayout.info/kbdus?arrangement=ANSI104) keyboard) typing shift-2, the keyboard symbol says "@" but a \" appears. I press symbol \] and \[ appears, etc.
* Non-Japanese Keyboard: use the layout as hardcoded into your OCM-PLD firmware - which can be BR, ES, FR, IT or US

More details: see OCM-PLD Pack at
- `esemsx3/src/peripheral/eseps2_spec/eseps2_spec_english.txt`
- `esemsx3/src/peripheral/keymap_work/scan_codes_us_jp.htm`
- `esemsx3/src/peripheral/keymap_work/scan_codes_set_2.htm`

Actually, my doubts began when realizing the dead/accents key (`'^¨) [is only partially mapped](#keyboard-mapping).
On [international MSX key matrix position r2b5](https://map.grauw.nl/articles/keymatrix.php) this key is present.
It enables easy entry of Roman symbols with diacritics, like &eacute;.
(These characters _are_ available in the Western layout SDBIOS.
But entry is different from classic Western MSX machines; the dead/accents key only works for half the accents!)

I finally realized there never were any non-Japanese MSX2+ machines.
Just like openMSX's `Boosted_MSX2+_JP`, MSX++ resembles the FS-A1WSX, arguably the most capable MSX2+ ever released.
(Which is also the reason why we have Execute and Cancel keys in MSX++!)
And that machine only implements the Japanese key matrix.
Mind you, I suppose the MainROM, responsible for translating the key matrix to typed characters, can be patched to
implement the dead/accents key.
You _could_ file a [feature request](https://github.com/gnogni/ocm-pld-dev/issues) for it 🙂.

Indeed, `MSXMEM.BAS`, part of [FRS's reverse engineering tools](https://frs.badcoffee.info/files/MSX_machine_reverse_engineering_utils.zip)
reports an MSX++ as Japanese on all counts: MSX-ID, `YY-MM-DD` date format, BASIC and keyboard.

Note: `make-sdb.cmd`/`make-sdbios.sh` have a Main-ROM choice for Western, Yen or Backslash layouts.
That choice only influences the _character set_; not the key matrix interpretation.

As an experiment, I dumped the ROMs of my trusty (Dutch) NMS8250 MSX2 built an SD-BIOS using that,
and booted OCM-PLD to (default) Non-Japanese keyboard mode.
With it, the _ on my PS/2 keyboard functions as DEAD key (MSX key matrix r2b5) - and F7 (KANA/Code) no longer as lock but as modifier.
Note that this also rewires a lot of other keys on rows 0-2, e.g., shift-2 is not @ but [, and so on, so it isn't very practical.
Especially: you can't type ')' because the 0 key (MSX matrix row 0, bit 0) does not have a shift variant on Japanese keyboards.
The reason the International MSX matrix uses matrix row 0, bit 0 with SHIFT is that the DEAD key (row 2, bit 5) 'uses up' room
that the Japanese matrix uses for _.

### Yen charset
The "Yen" charset is the same as any Japanese MSX contains.

![Turbo-R_JP complete font](images/openMSX_PRT_FONT_MSXTR_JP_Yen.png "Turbo-R_JP complete font")

### Backslash charset
The "Backslash" charset is the same as Yen, but then ¥ replaced by \.
It helps for more familiar DOS path names - for those that are more accustomed to \.

The `YENSLASH.COM` tool from OCM-PLD msxtools can be used to change Yen to backslash and vice versa, at runtime.

### Western charset
When you load an SD-BIOS with a 'Western' MainROM, these are the characters that can be shown on screen.
They are the same as, e.g., the NMS8250.

Taken from openMSX:
```
<2 rows with characters that could not be copy-pasted>
 !"#$%&'()*+,-./
0123456789:;<=>?
@ABCDEFGHIJKLMNO
PQRSTUVWXYZ[\]^_
`abcdefghijklmno
pqrstuvwxyz{|}~
ÇüéâäàåçêëèïîìÄÅ
ÉæÆôöòûùÿÖÜ¢£¥□□
áíóúñÑªº¿□¬□□¡«»
Ãã□□Õõ□□□□□□□□¶§
<4 rows with characters that could not be copy-pasted>
```

A full screenshot:

![MSX2_EN complete font](images/openMSX_PRT_FONT_MSX2_EN_Western.png "MSX2_EN complete font")

Entering these characters is not trivial. See next section.

### keyboard entry with Western font
I've tried two configurations.
Note that I have a Dutch Ansi104 keyboard, which is not recommended, i.e., not supported by OCM-PLD.
You'll miss the | and \ characters.

**Config/setup 1**:
* OCM-PLD host keyboard layout: US
* SD-BIOS MainROM: valid for both Western and Dutch NMS8250
* `KEYBOARD.COM /N`: **non-Japanese, i.e., International** (102/105)
* Physical keyboard: USB US-International QWERTY Ansi104

| Character wanted on screen     | Key(s) to press  | Remark                                       |
|--------------------------------|------------------|----------------------------------------------|
| _regular chars_                |                  |                                              |
| a-z                            | a-z              | same                                         |
| 0-9                            | 0-9              | same                                         |
| _numeric row_                  |                  |                                              |
| {                              | `                |                                              |
| - (minus)                      | -                | same                                         |
| _ (underscore)                 | =                |                                              |
| +                              | SHIFT+`: ~       |                                              |
| !                              | SHIFT+1: !       | same                                         |
| [                              | SHIFT+2: @       |                                              |
| #                              | SHIFT+3: #       | same                                         |
| $                              | SHIFT+4: $       | same                                         |
| %                              | SHIFT+5: %       | same                                         |
| =                              | SHIFT+6: ^       |                                              |
| ^                              | SHIFT+7: &       |                                              |
| "                              | SHIFT+8: *       |                                              |
| *                              | SHIFT+9: (       |                                              |
| (                              | SHIFT+0: )       |                                              |
| )                              | _not possible_!  | not possible to enter this char              |
| :                              | SHIFT+=: +       |                                              |
| SHIFT-DEAD/accent key          | SHIFT+-: _       | makes only half of the diacritics accessible |
| _chars right of o,p_           |                  |                                              |
| ]                              | [                |                                              |
| \` (backtick)                  | ]                |                                              |
| \\                             | \\               | same (ANSI104 keyb)                          | 
| }                              | SHIFT+[: {       |                                              |
| ~                              | SHIFT+]: }       |                                              |
| &#x7c;                         | SHIFT+\: &#x7c;  | same (ANSI104 keyb)                          | 
| _chars right of k,l_           |                  |                                              |
| ;                              | ;                | same                                         |
| &                              | ' (single quote) |                                              |
| \\                             | \\               | same (ISO105 keyb)                           | 
| ' (single quote)               | SHIFT+;: :       |                                              |
| @                              | SHIFT+': "       |                                              |
| &#x7c;                         | SHIFT+\: &#x7c;  | same (ISO105 keyb)                           | 
| _chars right of n,m_           |                  |                                              |
| ,                              | ,                | same                                         |
| .                              | .                | same                                         |
| /                              | /                | same                                         |
| <                              | SHIFT+,: <       | same                                         |
| >                              | SHIFT+.: >       | same                                         |
| ?                              | SHIFT+?: ?       | same                                         |
| _Accented characters_ (subset) |                  | awkward entry...                             |
| &auml;                         | F7+a             |                                              |
| &eacute;                       | F7+u             |                                              |
| &icirc;                        | F7+e             |                                              |
| Æ                              | F7+SHIFT+j       | Scandinavian ligature                        |
| ĳ                              | F7+;             | Dutch ligature                               |
| Ñ                              | F7+SHIFT+n       |                                              |
| _Greek_ (subset)               |                  |                                              |
| Φ                              | F7+SHIFT+2       | lower case phi                               |
| σ                              | F7+]             | lower case normal sigma                      |
| μ                              | F7+m             | lower case mu - has some logic to it         |
| _other_ (subset)               |                  |                                              |
| ƒ                              | F7+1             |                                              |
| ¿                              | F7+SHIFT+/       | has some logic to it                         |

Photo of all key combos. Note that not all 253 characters from the charset are present.
![keymap Western-International](images/SX1_2+_Western_INT-keymap.jpg "keymap Western-International")

Note that you can ['look up' the special characters](https://map.grauw.nl/articles/keymatrix.php):
find the wanted character in the 'International key matrix',
then type the corresponding key found in the 'Japanese key matrix'.
For instance, for '^' that is row 0, bit 6 in the INT matrix (plus SHIFT).
The JP matrix row 0, bit 6 reads '&' so that is what you need to type (using SHIFT+7) to get ^ on screen.

**Config/setup 2**:
* OCM-PLD host keyboard layout: US
* SD-BIOS MainROM: valid for both Western and Dutch NMS8250
* `KEYBOARD.COM /J`: **Japanese-106 (turns physical keyboard into 'positional system')**
* Physical keyboard: USB US-International QWERTY Ansi104

Note that this setup is a bit of a hack: 
telling OCM a Japanese 106 keyboard is connected but instead connecting a 104 keyboard leads to a few mismatches in PS/2 scancodes.
The effect is that '\' and '|' characters cannot be entered.
On an ISO105 keyboard, those _can_ be entered.

The results resemble [the keymap published by KdL](https://raw.githubusercontent.com/gnogni/ocm-pld-dev/master/docs/ocm%20western%20keymap.pdf) -
there are a few differences.

| Character wanted on screen     | Key(s) to press     | Remark                                   |
|--------------------------------|---------------------|------------------------------------------|
| _regular chars_                |                     |                                          |
| a-z                            | a-z                 | same                                     |
| 0-9-=                          | 0-9-=               | same                                     |
| !@#$%^&*()_+                   | _same_              | _numeric row, SHIFTed _                  |
| []{}                           | _same_              | _keys right of o,p_                      |
| ;':"                           | _same_              | _keys right of k,l_                      |
| \` (backtick)                  | \\                  | _keys right of k,l_                      | 
| ~                              | SHIFT+\\: &#x7c;    | _keys right of k,l_                      | 
| \\                             | _only on ISO105_!   |                                          |
| &#x7c;                         | _only on ISO105_!   |                                          |
| _nothing_                      | \` (backtick)       | MSX matrix: row 7, bit 6 - 'SELECT' key! |
| _nothing_                      | SHIFT+`: ~          | MSX matrix: r7b6 + r6b0                  |
| ,./<>?                         | _same_              | _keys right of n,m_                      |
| DEAD/accent key                | _only on JP 106_!   |                                          | 
| _Accented characters_ (subset) |                     | awkward entry...                         |
| &auml;                         | F7+a                | unchanged                                |
| &eacute;                       | F7+u                | unchanged                                |
| &icirc;                        | F7+e                | unchanged                                |
| Æ                              | F7+SHIFT+j          | unchanged                                |
| ĳ                              | F7+' (single quote) | moved                                    |
| &utilde;                       | F7+;                | moved                                    |
| Ñ                              | F7+SHIFT+n          | unchanged                                |
| _Greek_ (subset)               |                     |                                          |
| ω                              | F7+]                | lower case omega - moved                 |
| σ                              | F7+\\               | lower case normal sigma - moved          |
| μ                              | F7+m                | lower case mu - unchanged                |
| _other_ (subset)               |                     |                                          |
| ƒ                              | F7+1                |                                          |
| ¿                              | F7+SHIFT+/          | unchanged                                |

Again, a photo of all key combos:
![keymap Western-Japanese](images/SX1_2+_Western_JP-keymap.jpg "keymap Western-Japanese")

So, this 'hack':
* translates a lot more keys directly, e.g., typing \[ actually shows \[
* enables entry of ')'
* relocates key combo for a few special characters, and still makes for awkward entry
* makes it impossible to enter \\ and \| on Ansi104 keyboards
* does not map the DEAD/accents key
* still has a mismapping for \` (backtick) and ~ (tilda)

Technical reason for the latter is that the \`~-key maps to MSX 'SELECT'
(which MSX++ also maps from F8).
Unexpected aside: SELECT (and thus \` in this mode, with or without SHIFT) clears the command line in `COMMAND2.COM` v2.4x.
(`COMMAND-2.44-TNI/history.txt` mentions a few line editing key combos, but not this one)

Looking at an NMS8250 keyboard, there is a more physical explanation:
The \`~-key is located at the same place where US-International has the \\&#x7c;-key.
And where the \\&#x7c;-key is on the NMS8250 keyboard (left of backspace), there is _no key at all_ on a US-International keyboard.
So the positional system works perfectly - a bit too perfect!
