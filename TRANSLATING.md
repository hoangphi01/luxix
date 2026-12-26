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
3. **Where it goes.** Make a folder named `LUXIX` at the root of the card if there is none, and copy the LANG file into
   it (`A:\LUXIX\LANGJA.BIN`), with `OFLNOTO.TXT` if the zip has it. Copy the files, not the folder: on a Mac,
   replacing the card's LUXIX folder deletes your saved settings and your other packs. Keep the file names as they are.
4. **On the camera.** Card in, open LUXIX > SETTINGS > Language. Each pack shows its own name and the version it was
   made for, for example "0.3.2 r1". Pick it. A pack that needs a newer LUXIX is greyed out: update LUXIX first.
5. **After a power-on** the menus start in English and switch to your language by themselves about 10 seconds later.
   This is the safe delay while LUXIX reads the card, not a fault.

A pack made for an older LUXIX still works on a newer one. Texts it does not have yet show in English.

## Translate LUXIX into your language

1. Download the template for your LUXIX version, `LUXIX-<version>-template.txt`, from the release on GitHub. Save it
   as `<code>.txt` in UTF-8, for example `pl.txt`.
2. Fill in the lines that start with `@`:
   - `@code` - your language's code, for example `pl`;
   - `@name` - your language's name, written in your language;
   - `@status draft`;
   - `@revision 1`;
   - `@translator` - your name, for the credit. It stays in the text file, never in the pack.
3. Under each English line, write your translation after `= `. Leave it empty where you have none: that text shows in
   English. Write `=? ` to mark a translation you are not sure of. Never change an English line.
4. Lines marked `keep` (IN, OUT, MAX) stay in English. So do key names (SET, DISP., Q.MENU) and film, LUT, brand and
   file names.
5. Keep close to the English width: each text says its screen, its size and the room it has. Left-to-right scripts
   only for now.
6. Send the file as a GitHub issue
   ([the Translation form](https://github.com/hoangphi01/luxix/issues/new?template=translation.yml)) or as a pull
   request. We build the pack, check every screen and publish it as r1 for that LUXIX version, on its own GitHub
   release with its own name (never mixed into a LUXIX release), and the install guide's language list links it; a
   corrected file becomes r2. Your name from `@translator` is credited on the website, not on the camera. By sending the file you agree that
   it is published under the GPLv3 with LUXIX.
7. A new LUXIX version comes with a new template. We carry your translations over; texts that changed show in English
   until they are translated again.
