Although Link’s Awakening was released in four different languages (Japanese, English, French, German), numerous fan translations popped up over the years.

Usually these translations resorted on binary hacking, Having a disassembly makes translating the game much easier.

_This is a work in progress. Until this guide is completed, you can browse Kelsey's [translation guide](https://gist.github.com/KelseyHigham/06d91c96c542f3a3f16360934245774e) and [notes](https://gist.github.com/KelseyHigham/259d82d89be8a93c7f534d3b029a8d30)._

## 1. Setup

First, for your new target language, choose a two-letters code (ex. Esperanto -> `EO`)

### Editing the Makefile

In the Makefile, duplicate the section for your source language. If you're editing the English version, duplicate the French or German version instead.


In this new section, replace every mention of your source language with your new language.

You'll typically want to replace:
- The target name (ex. `azlf.gbc` -> `azleo.gbc`)
- The language code (ex. `-DLANG=FR` -> `-DLANG=EO`)
- The path to the directory containing localized resources (ex. `revisions/G0/` -> `revisions/E0`)

> Notes:
>
> - These compile flags set header values which aren't displayed in the game: `--non-japanese`, `--title "ZELDA"`, `--game-id "AZLX"`. They might get displayed by some emulators. You can change them, or leave them alone.
> - If you want, you can change the version. It gets passed to `src/options.asm`.
> - Once you've verified that everything works, you can delete the azlx-r1_LDFLAGS line. it just fills unused space with garbage data from another language's ROM, to match the checksum of the original release. Same for the filename at the end of the src/main.azlx-r1.o: line.

### Editing src/options.asm**

`src/options.asm` contains (among others) build options relevant to each language.

Copy-paste one of these blocks, and replace the original two-letters language code with your own (ex. `ELIF ("{LANG}" == "FR")` -> `ELIF ("{LANG}" == "EO")`).

## 2. Translation

### Translating the main script

### Translating the end credits

### Translating the menus

### Translating the shop signs

## 3. Advanced modifications

### Adding new characters to the dialogs font

### Adding new characters to the player name selection screen

### Using the built-in diacritics support

### Adding extra diacritics

## 4. Reference projects

- _TODO: add tobiasvl norvegian translation_
- _TODO: add toki pona translation_
- _TODO: add Turbo Français mod_
