# MSX++ quick reference

## Introduction

So, I bought an SX1-mini+.
(I later found out it's revision 6.5 (Feb-2022) with KdL firmware v3.9.) 
It's a great little MSX2+-like device. Plug in a μUSB adapter, PS/2 keyboard, VGA cable, a FAT16-formatted μSD card with some apps -- and you're on your way.

With the device, I received a [Google Drive link](https://drive.google.com/drive/folders/1aQj2itLTB0EZ9fxqisbFiFOQV354ZSqM) with manuals.
The manuals helped me on my way initially, but I was struggling to find out how to use all 
this [nifty device's extra features](https://www.8bits4ever.net/product-page/sx-1-mini-msx2-fpga): 
SMART commands, Wi-Fi, tape/cassette, MIDI out, Nextor DOS via SD-BIOS - and more!

The result of my searches is documented here; I hope it is useful for others.
I've tried describing it for all OCM-PLD/MSX++ devices.
Since Autumn 2023 I also own an SX2 with firmware 3.9.1.
For the others I had to go by documentation.
Corrections/PRs are welcome!

This Wiki is updated for OCM-PLD 3.9.2 released 29 June 2025.

## Contents
* [Q&A](Q&A#qa)
* [Howtos](Howtos#howtos)
* [tools](tools#what-tools-are-available)
* [MegaSD vs. Nextor](MegaSD%20vs.%20Nextor)
* [CPU Speeds](cpu-speeds)
* [dipswitches](dipswitches-keys-and-charsets#dip-switches--status-leds)
* [keymapping and key combos](dipswitches-keys-and-charsets#keyboard-mapping)
* [keyboards vs. charsets](dipswitches-keys-and-charsets#keyboards-keyboards)
* [Developing & tool usage](developing-and-tool-usage)
* [open questions](open-questions-and-wishes#open-questions)
* [wishes](open-questions-and-wishes#wishes)
* limitations:
  * [not-emulated features](limitations#not-emulated-features)
  * [comparison to openMSX Boosted_MSX2+](limitations#comparison-to-openmsx-boostedmsx2)
* [slot layout](slot-layout#msx-bios-rom-layout)
