# Score editor

An editor for classical scores, from piano solo to full orchestra, for Windows and Linux. Notes go in from the keyboard, from picture palettes, or with the mouse, and a bar that does not add up can always be mended.

![The editor](picture.png)

**[Download the latest version](../../releases/latest)**

This is an early version, for trying out. Keep copies of anything that matters.

## Windows

Download `score-editor-windows-x64.zip`, unpack it, and run `score-editor` in the folder it makes. The program is not signed, so Windows may warn the first time: choose "More info", then "Run anyway".

## Linux

Works on Arch, CachyOS, Fedora, Debian, Ubuntu and others from about 2022 on. There is nothing to install:

    tar xzf score-editor-linux-x64.tar.gz
    cd "Score editor"
    ./score-editor

It needs a graphics driver with Vulkan, and ALSA or PipeWire for sound.

## Starting out

- Numbers are lengths (5 is a crotchet, 4 a quaver), letters are notes, 0 is a rest.
- Up and down move the last note by a semitone; left and right change its length.
- Space plays, with a playhead, rewind and fast forward.
- Instruments (Ctrl+I) has the whole orchestra, organ, voices, choirs from SA to SSAATTBB, and a form for your own.
- F1 shows all the keys. F5 lets you write notes by clicking on the stave.
- It opens MusicXML from other programs, and exports MusicXML and PDF. Sibelius files open only on Windows with Sibelius 6 and the free Dolet 6 add-on, and that has not yet been tried with the real Sibelius.

## Problems

Please [open an issue](../../issues) saying what you did, what happened, and which system you use.

## Other people's work

The program contains Verovio (LGPL 3.0 or later) and other free software and fonts; `THIRD-PARTY.md` and `licences` in each download list them. The `relinking-kit` files are only for anyone who wants to put their own changed version of Verovio into the program.
