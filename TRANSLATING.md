# Translating LUXIX - camera language packs

LUXIX on the camera speaks English and Tiếng Việt out of the box. Every other language is a free language pack: one
small file on the card. This page is for two kinds of people: someone who wants their language on the camera, and
someone who wants to translate LUXIX into a new language.

LUXIX is for the Panasonic LUMIX **GX9 (model MC282) only**.

## Put a language on your camera

1. **What to download.** Open the LUXIX website, page Languages, and download your language's zip, for example
   `LUXIX-0.3.2-lang-ja-r1.zip`. Pick the pack made for your LUXIX version: LUXIX > SETTINGS > About shows yours.
   If a pack has several revisions, take the highest r: r2 fixes r1.
2. **What is inside.** `LANG<CODE>.BIN` is the language. Its letters are inside it, so you do not need a font. The
   Chinese and Japanese zips also hold `OFLNOTO.TXT`, the licence of the Noto font those letters come from. The camera
   never reads it; keep it next to the pack.
3. **Where it goes.** Copy the pack's files - the LANG file, and `OFLNOTO.TXT` if the zip has it - into the `LUXIX`
   folder at the root of the card (`A:\LUXIX\LANGJA.BIN`). That folder comes from the LUXIX 0.3.2 kit and holds your
   settings file, `LUXIXCFG.BIN`. LUXIX never creates files, so a folder made by hand has no settings file and nothing
   is saved. No `LUXIX` folder on the card yet? Copy the kit's `LUXIX` folder first
   ([install guide](https://hoangphi01.github.io/luxix/install.html), Step 5). Copy the files, not the folder: on a
   Mac, Finder's "Replace" deletes the card's `LUXIX` folder, with your saved settings and your other packs. Keep the
   file names as they are.
4. **On the camera.** Card in, open LUXIX > SETTINGS > Language. Each pack shows its own name and the version it was
   made for, for example "0.3.2 r1". Pick it. A pack that needs a newer LUXIX is greyed out: update LUXIX first.
5. **After a power-on** the menus start in English and switch to your language by themselves about 10 seconds later.
   This is the safe delay while LUXIX reads the card, not a fault.

A pack made for an older LUXIX still works on a newer one. Texts it does not have yet show in English.

## Translate LUXIX into your language

Download one file, fill it in, send it back. Nothing to install, rename or convert. Left-to-right scripts only for
now.

### 1. Download the file

[LUXIX-0.3.2-template.json](https://github.com/hoangphi01/luxix/releases/download/v0.3.2/LUXIX-0.3.2-template.json),
from the v0.3.2 release on GitHub. Each LUXIX version has its own template file, on its own release.

### 2. Fill it in

The file starts with these six steps:

> 1. Open this file in any text editor (Notepad, TextEdit, VS Code).
> 2. In "language", fill in your language's name, its code and your name (your name is credited on the LUXIX
>    website).
> 3. In each text, replace REPLACE HERE WITH YOUR LANG with your translation, between the quotes. Any character is
>    fine.
> 4. Never change "english" - the camera finds each text by it.
> 5. Keep about the length of the English ("fits" says how much room there is). Not sure of a translation? Set
>    "unsure" to true. A text you leave as it is shows in English.
> 6. Save the file and send it with the Translation form: https://github.com/hoangphi01/luxix/issues/new?template=translation.yml

### 3. Send it

Open the [Translation form](https://github.com/hoangphi01/luxix/issues/new?template=translation.yml) (it needs a free
GitHub account), write your language, drag your `.json` file into the "Your file" box and submit. Send the file as it
is: no renaming, no converting. If you know GitHub, a pull request with the file works too.

By sending the file you agree that it is published under the GPLv3 with LUXIX.

## Improve Japanese or Chinese

These two files come with the current translation already filled in:

- Japanese: [LUXIX-0.3.2-template-ja.json](https://github.com/hoangphi01/luxix/releases/download/v0.3.2/LUXIX-0.3.2-template-ja.json)
- Simplified Chinese: [LUXIX-0.3.2-template-zh-Hans.json](https://github.com/hoangphi01/luxix/releases/download/v0.3.2/LUXIX-0.3.2-template-zh-Hans.json)

Change what you would improve, put your name in "translator", and send the file back the same way. The improved pack
comes out as the next revision, for example r2.

## What happens next

We check your file and fix small slips, such as a missing quote or comma. Then we build the pack, check every screen
and publish it as r1 for that LUXIX version. A community pack gets its own GitHub release with its own name, so nobody
mixes it up with the main LUXIX release, and the install guide links your language to that release. (The first two
packs, Japanese and Simplified Chinese, came with LUXIX 0.3.2.) A corrected file becomes r2. Your name is credited on
the LUXIX website, not on the camera.

## New LUXIX versions

A new LUXIX version comes with a new template file. We carry your translations over; texts that changed show in
English until they are translated again.
