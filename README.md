# Concento

Concento (Italian: sounds in harmony) is an editor for classical scores, from piano solo to full orchestra, for Windows, Mac and Linux. **It turns PDFs and scans of printed music into scores you can edit, play and export.** Writing is quick from the keyboard, and pages are laid out as a publisher would do it.

**[Download the latest version](../../releases/latest)**

![The editor](picture.png)

This is an early version, for trying out. Keep copies of anything that matters.

## Turn a PDF into a score

Open a PDF, or a picture of a page (PNG, JPEG, TIFF, BMP or WebP), as you would any other file. Concento reads the notes, the words under them and the title, and gives you a score to correct, transpose, lay out again, play, or save as a clean PDF to print, with a separate part for each player if you want.

![A scanned page, and the score Concento made of it](pdf.png)

*Above: a page made to look like a poor scan, crooked and grainy. Below: what Concento made of it, before any correcting. All 105 notes are right. It missed one syllable, the hyphens in "evening", the composer and two of the names beside the staves.*

- **Any PDF of printed music:** scanned pages, and PDFs made by other music programs.
- **It stays on your computer.** Pages are read there and are not sent anywhere.
- **It shows you where to look.** The bars it was least sure of are marked in yellow, and F8 goes from one to the next. A bar with too many or too few beats can always be mended.
- **Words are easy to put right.** Click one and type, or move it to the next note with Alt+Right.

The first time, Concento offers to fetch its scan reader, once only: about 270 MB on Windows, 320 MB on Linux and 260 MB on a Mac. After that it needs no internet. A page takes about 15 to 30 seconds.

What to expect:

- There will be some mistakes, so check the result against the page. Hairpins, pedal marks and metronome marks are the likeliest to be missing or wrong. It is meant for printed music, not handwriting.
- If a PDF is marked as no copying, Concento asks you to agree that it is for personal use only before it reads it. PDFs that need a password are not opened.
- On Linux it needs an Intel or AMD processor (64-bit). On a Mac it needs an Apple processor and macOS 15 or newer.

## Open files from other programs

- **MuseScore** (`.mscz` and `.mscx`, from version 3 on), **Dorico** projects (`.dorico`, tried with versions 5 and 6) and **MusicXML**, on any system.
- **Sibelius** (`.sib`) only on Windows with Sibelius 6 and the free Dolet 6 add-on. This has not yet been tried with the real Sibelius. From any version that can export MusicXML, use that instead.

It exports PDF, MusicXML, and sound as WAV or MP3.

## Write music

- Numbers are lengths (5 is a crotchet, 4 a quaver), letters are notes, 0 is a rest.
- Up and down move the last note by a semitone; left and right change its length.
- Everything is also in picture palettes to click or drag, and F5 lets you write notes by clicking on the stave.
- Ctrl+L types or pastes the words of a song.
- Instruments (Ctrl+I) has the whole orchestra, organ, voices, choirs from SA to SSAATTBB, and a form for your own.
- Layout has ready-made looks (Standard, Classic, Modern, Spacious, Compact and Large print), and every size and space to adjust.
- F1 shows all the keys.

## Hear it

Space plays, with a playhead, rewind and fast forward. Concento has sounds of its own. For better ones, choose sfizz under "Play with" in the Sounds window: it plays real recordings of orchestral instruments, organ and choir (the choir sings "aah", not the words). Concento offers to fetch only the recordings your score needs.

## Install it

### Windows

Download `concento-windows-x64.zip`, unpack it, and run `concento` in the folder it makes. The program is not signed, so Windows may warn the first time: choose "More info", then "Run anyway".

### Mac

Download `concento-mac.dmg`, open it, and drag Concento to Applications. It needs macOS 13.3 or newer and runs on Apple and Intel processors.

The program is not registered with Apple, so the Mac refuses to open it the first time. After that first try, go to System Settings, "Privacy & Security", and choose "Open Anyway" near the bottom.

The Mac version is new. It passes the automatic tests, but nobody has used it by hand yet, so please [say](../../issues) how the sound and trackpad behave. The F keys may need the fn key held down.

### Linux

Works on Arch, CachyOS, Fedora, Debian, Ubuntu and others from about 2022 on. There is nothing to install:

    tar xzf concento-linux-x64.tar.gz
    cd Concento
    ./concento

It needs a graphics driver with Vulkan, and ALSA or PipeWire for sound.

## Problems

Please [open an issue](../../issues) saying what you did, what happened, and which system you use.

## Other people's work

Scans: uses [homr](https://github.com/liebharc/homr), licensed under AGPL-3.0, for the notes, and RapidOCR for the words. The music is engraved by Verovio (LGPL 3.0 or later). The recordings come from VSCO 2 Community Edition, Sonatina Symphonic Orchestra and the cello by Karoryfer Samples and bigcat instruments. `THIRD-PARTY.md` and `licences` in each download list these and everything else in the program.

The `relinking-kit` files are only for anyone who wants to put their own changed version of Verovio into the program.
