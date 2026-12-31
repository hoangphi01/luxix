# WEB_STATUS - LUXIX public landing site

> **Name:** From 2026-12-23 the project is renamed LUXIX, with a direction focused on
> LUMIX: its own interface and bespoke features. NOVAX9 stays only where it names what builds up to 0.3.1 show. The site itself says
> LUXIX since 2026-12-23.

Living tracker for the public site (`github.com/hoangphi01/luxix`, served at
<https://hoangphi01.github.io/luxix/>). This is the PUBLIC repo: the landing site + the release materials.
No reverse-engineering addresses, loader/payload internals or keys live here. When in doubt, leave it out.

**Last updated:** 2027-01-01

**Current versions:** latest **0.3.2** (released 26 Dec 2026); stable **0.2.3** (the rollback). The one-time firmware
stays in the 0.1.0 release.

## Known issues: exFAT cards and some lenses (2027-01-01)

Two user reports (discussion #26, issue #27) showed that 0.3.2 saves nothing on an exFAT card, and a report on #9
showed the film-menu freeze with a Panasonic 20mm f1.7 on 0.3.1. In every site language:
- `pages/limitations.html`: the new row `i23` (Not fixed; @sengE1009, @jsunny1998); `i8-notes` (the Panasonic
  report, the 20mm out of the not-reproduced list, 0.3.1; @BrandonChang89 credited); `i1-notes` ("some lenses").
- `faq.html`: `a-keep-r2` (FAT32 only, the About line) and `a-cardfull` (a camera-formatted card over 32 GB is exFAT).
- `install.html` `in-prep` and `get-started.html` `gs-needs`: "32 GB or less, formatted in the camera".
- `changelog.html` `cl-032-10`: "some lenses" and the card rule.
- `pages/tribute.html`: @sengE1009 and @BrandonChang89 added, @jsunny1998 extended (CONTRIB, JSON-LD, noscript).
- README (the Status rows), docs/OPEN-PROBLEMS.md (exFAT saving; the lens line), DOCS_GUIDE.md.

## Spanish language pack (2026-12-26)

The first community camera-language pack: Spanish (`es`, card file `LANGES.BIN`, made for 0.3.2, r1), translated by
Luis Salas (@Dreamspain-76, issue #25), on its own GitHub release `lang-es-r1` (`LUXIX-0.3.2-lang-es-r1.zip`), not the
v0.3.2 release. In every site language:
- `pages/languages.html`: a Spanish row like the ja / zh-Hans rows (Español, `lp-n-es`, `es`, `LANGES.BIN`, 0.3.2 r1,
  the zip on `lang-es-r1`), with "Translated by Luis Salas" under the language (`lp-by-es`, the existing muted small
  line); the meta description, the zip line (`lp-zip`) and the card tree (`ft-es`) name it.
- `install.html#language`: a Spanish row (`lg-n-es`) linking the zip on its release; `lg-p1` names the packs so far
  (Japanese, Simplified Chinese, Spanish); `lg-1v` and the card tree list `LANGES.BIN`. `lg-av-more` (the first two
  packs came with 0.3.2) stays as it is: still true.
- Home `n32-1p` and Get Started `gs-dl-lang` name Spanish beside Japanese and Simplified Chinese; so does the README
  Status row.
- `pages/tribute.html`: a new group, Translations (`lang`, icon `languages`), with @Dreamspain-76 (Luis Salas); the
  JSON-LD ItemList (20 people) and the `<noscript>` list follow.
- Unchanged on purpose: the 0.3.2 changelog entry (`cl-032-3`) and the "first two packs came with 0.3.2" lines
  (Contribute `ct-lang-6`, CONTRIBUTING.md, TRANSLATING.md) say what 0.3.2 shipped.
- After the release went live: the Spanish row's SHA-256 holds the `lang-es-r1` SHA256SUMS value (checked against the
  downloaded zip). The Spanish zip holds no `OFLNOTO.TXT` (only `LUXIX/LANGES.BIN`, `README.txt`, `SHA256SUMS`: its
  letters come from the font of the LUXIX menus), so the font licence comes with the ja / zh-Hans zips only. Every text
  that said each zip holds it now says so, in every language: `lp-zip`, `lp-how2-r2` (the `lg-warn` wording, "if the
  zip has it"), `lp-font`, `install.html` `lg-5v` and the card trees' `ft-ofl` ("the font licence (ja, zh)"; zh
  日语、中文, ja 日・中: measured at 390 px, the line is no longer than the tree's longest one in any language, so
  no box got wider and vi, zh, ja still fit). `lg-warn`, FAQ `a-lang`, Guide `g-lang-4` / `alt-14` and TRANSLATING.md
  already said "if the zip has it".

## Install page by task (2026-12-26)

Owner 2026-12-26: the install page asks "What do you want to do?" first. Under the title, 6 buttons (Install from
scratch, Update, Install a language, Install your own LUTs, Go back or uninstall, Camera will not start) each open one
panel; Install from scratch is open by default, so the bare URL still shows Steps 1-6. In every site language:
- Without JavaScript every panel shows, in order (before, the update steps were hidden). Old links keep working:
  `install.html#custom-luts`, `#language`, `#controls`, `#mix` and `#uninstall` open the panel that holds them, and
  the target lands below the sticky header (before, the header covered it). The recovery section has its own anchor,
  `#recovery`, and is no longer hidden while reading the update steps; its IBIS "stop at once" box comes first.
- Go back or uninstall gives the steps back to 0.2.3, the stable version (`in-back-023`, the same facts as the FAQ
  answer `a-stable-r2`).
- Each task panel ends with a link to the recovery panel; the Update panel has its own copy of the one-project-per-card
  warning.
- Six existing button labels that ran past a 390 px phone are shortened (`docs/LOCALIZATION.md` rule 14): the one-time
  firmware button (es, fr, uk, ja), the card files button (es) and the FAQ button (ru).
- Follow-up the same day, after an independent review of the live page:
  - The six buttons use the existing two-column grid (one column up to 720 px). Before, from 536 to 744 px, labels in
    9 languages squeezed their icons and the German back label ran past its button.
  - Every button keeps its full icon at 390 px, measured with the icon (rule 14): the one-time firmware button has a
    new English label, "Get the one-time firmware (0.1.0)" (`in-dl-btn-r2`); shorter card files (es, fr, ru, uk)
    and FAQ (es, fr, uk) labels; German "Zurück oder deinstallieren".
  - The Download box (`in-dl-latest-r2`) links the Update panel instead of naming a tab that no longer exists, says new
    releases change only the card files, and lists `README.txt` in the kit.
  - The Update panel shows the one-project-per-card box before its steps; the language and LUT panels end with the
    "Camera will not start?" line like the others; the ru and uk lead lines say "the steps you need".

## 0.3.2 sweep (2026-12-26)

Swept for 0.3.2 in every site language (en, vi, ja, zh, de, fr, it, ru, uk, es):
- `install.html`: the latest-release link of `in-dl-latest` points at v0.3.2 (the link text and "If 0.3.2 gives you
  trouble" follow). `in-dl-latest` names the card kit `LUXIX-0.3.2.zip` (`GX9LDR.BIN`, `NOVALUTS.BIN`, the `LUXIX`
  folder, `SHA256SUMS`) and, for an update, copying the kit's `LUXIX` folder when the card has none; the Download
  file table has a `LUXIX\LUXIXCFG.BIN` row (`in-f6`, Step 5). The v0.1.0 links (the one-time firmware) and the
  v0.2.3 links (the stable rollback) stay; the `releases/latest` links follow the newest release by themselves.
  Choose a language lists the available languages: English and Tiếng Việt built in, 简体中文 and 日本語 each linked
  to its zip on the v0.3.2 release.
- `index.html`: the support numbers (`kofi-why`) as of 0.3.2: 12 firmware flashes, 34 test builds, over 260 hours in
  21 days.
- `pages/languages.html` (the language packs): indexed (`index, follow`), in `SITEMAP_META`, so the sitemap lists it
  in every language.
- `pages/limitations.html`: the AF-lens flash rows (`i18`, `i19`) are removed: no user has reported the flash since
  0.2.3, so it is not a known issue (the known issues are #9 and #5). FAQ `a12` says the 0.2.3 fix is not yet tested
  with an autofocus lens and asks for reports. `pages/contribute.html`: the tester asks (`ct-n1p`, `ct-n2p`, `ct-n3t`)
  say "on 0.3.2" in the page markup too (the dictionaries already did); `ct-n2t` / `ct-n2p` keep the AF-lens ask.
- Already 0.3.2 before this sweep: the changelog's 0.3.2 (Latest) entry, the home page's New in 0.3.2 and its head
  meta / JSON-LD, the Get Started card-files link (v0.3.2), the theme pages' 0.3.2 text; the pictures are in the
  next section.
- Facts pass after the release, every language, against the 0.3.2 release notes: no `LUXIX` folder on the card means
  copy the kit's (LUXIX never creates files; install, FAQ, language packs, guide); English for about 10 seconds after
  a cold boot; the brand choice is not saved yet, like recipes (home, changelog, guide, safety, limitations); the
  changelog's 0.3.2 entry warns against Finder's "Replace" and names the greyed "needs newer LUXIX"; What LUXIX
  does has a 0.3.2 line (`d-l4c`); the install flow's card files include the `LUXIX` folder, and its editable
  diagram (`docs/install-flow.drawio`) says LUXIX; README and `docs/DEVELOPER.md` / `docs/OPEN-PROBLEMS.md` say 0.3.2.
- Translating (2026-12-26): the .txt template is gone. Translators download one JSON file (`LUXIX-0.3.2-template.json`,
  or `-ja` / `-zh-Hans` to improve), fill it in and send it back as it is with the Translation form (Language / Your
  file / Anything we should know?). Contribute `#language-packs` (`ct-lang-*`), Language packs `#translate` (`lp-tr*`,
  new), install `lg-av-more` (the first two packs came with 0.3.2; community packs get their own release), every
  language.
- Home showcase (2026-12-26, owner: one flat screen per row, not tilted, the themes alternating): DETAIL Classic, FINE-TUNE Matcha Fuji,
  the colour wheel Strawberry Light, FINE-TUNE from the quick switch DARK NIGHT (`v032/showcase/`); the stacked pictures
  are removed.
- Follow-ups (2026-12-26): What comes next (`cl-next-r2`) and the README Status "Next" row name the brand choice beside
  recipes as the next things saved on the card; Contribute `ct-k7p-r2` says 205 golden vectors (the count in
  `tools/novalut/vectors.json.gz`); the French guide picture text `alt-14` has a no-break space before its colon.

## 0.3.2 pictures (2026-12-26)

Every camera screen on the site comes from the final 0.3.2 builds: the clock reads 09:41 and ABOUT shows the settings
read from the card. The new files keep the names, sizes and formats of the files they replace, metadata stripped;
captions and alt texts name the screen only, in all 10 languages. The old `v030/` and `v031/` files stay in the repo.

- Classic, `assets/img/v032/` (the home page and the Guide):
  - 720x480 png + webp: `home`, `homebar`, `films`, `detail`, `finetune` (PORTRA 160NC), `finetunew`, `finetuneq`,
    `custluts`, `wheel`, `settings` (with the Brands and Language rows), `about`, `recipes`, and the new `language`
    (the LANGUAGE list), `langguide` (How to add languages, page 2) and `brands` (the BRANDS list); `evf` is 1280x720.
  - `chip` and `hero` (jpg + webp, 1440x960), the live-view chip and the quick-switch bar over the owner's photos:
    0.3.2 draws the same pixels, so they are byte-identical copies of the `v030/` files.
  - `stage/`: the tour's camera-back images with the 0.3.2 screens - `gx9-home`, `gx9-homebar`, `gx9-custluts`,
    `gx9-creative` (1200x698 webp) - and `real-back` (1200x708 transparent webp): the owner's GX9 photo from the
    back with the 0.3.2 FILM > CREATIVE screen on its rear LCD (the photo's own light and colour), the back half
    of the home page's front / back pair (`#gx9`).
  - `hero-layers.png` / `.webp` (2144x1440, transparent): the landing hero, the HOME screens of the six themes
    layered with Classic on top, re-shot with the 09:41 clock.
- The home page still uses three files from `v030/stage/`: `gx9-qs` and `gx9-chip` (their screens are unchanged in
  0.3.2) and the real photo `real-front`. The old `v030/stage/real-back` (NOVAX9 0.3.0 on the rear screen) stays
  for history; no page points at it. No page points at `v031/` any more.
- README: "The look LUXIX brings" shows `v032/films.png` (the FILMS shelf, COLOUR tab); no README picture points
  at `shots/v020-*.png` any more (the files stay for old links).
- Guide: 13 Language and 14 Brands now have pictures (the LANGUAGE list, How to add languages page 2, the BRANDS
  list) in the guide's showcase rows.
- Theme pages: DARK NIGHT, Strawberry Dark, Strawberry Light (`assets/img/themes/darknight`, `sbdark`, `sblight`) and
  Christmas (`assets/img/xmas/`) - the 10 menu screens of each (`home`, `films`, `detail`, `finetune`, `wheel`,
  `recipes`, `custluts`, `settings`, `about` at 720x480 png + webp; `evf` 1280x720) re-rendered from that theme's final
  0.3.2 build. Their live-view composites (`chip`, `qs`) came out byte-identical and stay. Matcha Fuji
  (`assets/img/themes/matcha/`): `home`, `films`, the LUTS tab (`custluts`) and `about` with the 09:41 clock (only the
  clock changed).

## LUT converter: colour match (2026-12-23)
- Each converted row shows "Colour match on LUXIX: N% (estimated)" and a thin bar (`assets/js/meter.js`, new; two
  page-local CSS rules `.cv-row .meter`; the bar is aria-hidden, the number is in the text). The number: 4,913 test
  colours (the 17x17x17 sRGB grid) go through LUXIX's model of how the camera applies a LUT; it is the share within
  CIEDE2000 2 of the file on a computer, a whole percent, 100 only when every colour passes. It follows the format
  buttons (.CUB / .S5L) and is worked out once per file and format (a new name keeps it). The note after the preset
  paragraph says it is an estimate, not measured on a camera.
- Presets: the same number against the converter's own model, plus "Approximate: N of M preset settings carried over."
- Black-and-white looks show no bar and no number (`BW_POLICY = "hide"` in meter.js): grey output, or since
  2026-12-23 one tint per lightness (toned looks: sepia, selenium, split toning; `TINT_C` in meter.js). The note says
  "Black-and-white looks, plain or toned (sepia, for example), show no match estimate yet." A row that fails to
  convert shows no bar either; its line says the reason once, in the page's language (the engine's English words only
  when no translated sentence fits).
- Copy: the site no longer says a .cube is converted "exactly" (converter note, FAQ, home-page footnote, README), in
  every language.
- `tools/novalut/test_convert.mjs` checks meter.js against `expect_meter` in `vectors.json.gz` (the same table bytes
  and colour count, statistics within 1e-9) and the settings count against `expect_count`.

## Christmas theme, landing page only (2026-12-20)
- The theme CSS lives in `site/assets/css/site.css` (the `CHRISTMAS THEME` block, site.css v=25). The landing page turns it
  on with its switch; `pages/christmas.html` (12 Christmas screens from the real payload, `assets/img/xmas/`) has
  `<html class="xmas">` fixed, no switch. Every other subpage stays Classic. `html.xmas` re-points the site variables to the camera theme
  (evergreen surfaces, snow ink, gold stays the accent, red for the wordmark and decoration). Garland on the header and
  footer, slow snow behind the content (static under reduced motion).
- On by default. The icon-only nav button `#theme-btn` (reuses `.nav-btn`; palette / sparkles; its translated name goes to aria-label + title) switches to Classic and back;
  the choice is kept in `localStorage` `novax9-theme`. Labels `th-classic` / `th-xmas` in all 10 languages.
- To retire after the season: on the landing page delete the pre-paint script under `theme-color`, the button, its
  script and the two dict keys; the CSS block in site.css can stay for pages/christmas.html.

## Post-release stale sweep (2026-12-20)

Pre-release wording removed now that 0.3.1 is out: the FAQ question "When is it coming out?" is now "Is it out yet?
Where do I download it?" and the FAQ meta description says where to download it, in every language; the home's 0.2.0
HOME caption no longer carries the "(in 0.3.0 every tile opens)" note; README says "experimental" (no longer
"experimental pre-release"). The tour stage images `gx9-home`, `gx9-homebar`, `gx9-custluts` now show the 0.3.1
screens (HOME page 1 with PHOTO / VIDEO "soon" and the page dots); the quick-switch screen is unchanged in 0.3.1.

## 0.3.1 sweep (2026-12-19)

Swept for 0.3.1 in every site language (en, vi, ja, zh, de, fr, it, ru, uk, es): `changelog.html` (0.3.1 Latest entry
`#v031`, 0.3.0 keeps its dated entry, "What is next - 0.3.2"), `get-started.html` ("New in 0.3.1", v0.3.1 download link,
0.2.3 stable rollback unchanged), `install.html` (update steps: About NOVAX9 now under SETTINGS; 5 new `#controls`
rows - DETAIL, FINE-TUNE, page 2 wheel + Reset all..., the dial rule, DISP. info), `pages/guide.html` (12 sections: new
DETAIL, FINE-TUNE, colour wheel and quick-switch FINE-TUNE; screens re-rendered into `assets/img/v031/`), `faq.html`
(new "Can I fine-tune a look?" Q&A, version answers to 0.3.1; JSON-LD generated from the visible Q&A), `index.html`
(the "New in 0.3.1" showcase, carousel pictures, safety stats 0.3.1 / 109 checks, JSON-LD version),
`pages/safety.html` ("How 0.3.1 protects your camera", anchor `#v030` kept; HDMI hands-off; reserve and checks
updated), `pages/limitations.html` (cut-short film descriptions fixed in 0.3.1; #5 could not be reproduced by a
tester on 0.3.0, still open; #9 and the AF-lens flash still open in 0.3.1), `documentation.html`,
`pages/contribute.html`, `README.md`, `docs/OPEN-PROBLEMS.md`, `DOCS_GUIDE.md`. `0.3.0` stays where it states
history ("since 0.3.0", the 0.3.0 changelog, the converter's format note).

## 0.3.0 sweep (published 2026-12-17)

Swept for 0.3.0 (EN + VI in step): `changelog.html` (0.3.0 Latest entry; 0.2.3 stays Stable), `install.html`
(new-in callout, update steps, 8 new control rows, the CUSTOM LUTS section `#custom-luts`), `get-started.html`
("New in 0.3.0" list, v0.3.0 download link, 0.2.3 stable rollback), `faq.html` (updated answers + 5 new Q&A incl.
"Is LUXIX safe for my camera?", FAQ JSON-LD in step: 24 = 24), `pages/safety.html` ("How 0.3.0 protects your
camera", `#v030`), `documentation.html`, `pages/limitations.html` (i16 / i18 "still open in 0.3.0"; nothing closed,
no new rows), `README.md` (badges, headline, What's new, Status rows), `luts/README.md` (how to load the sets),
`docs/OPEN-PROBLEMS.md`, `DOCS_GUIDE.md`.

Published 2026-12-17 (0.3.0): markers resolved, release date set, converter indexed + in the sitemap, home page
redesigned. Remaining items below are post-0.3.0.

Pre-publish checklist [historical, 0.3.0 - all done]:
- [x] GitHub release **v0.3.0** created (GX9LDR.BIN + NOVALUTS.BIN + SHA256SUMS + notes); every `publish with v0.3.0`
      marker resolved (release date, v0.3.0 links).
- [x] RECIPES shipped in 0.3.0; the recipes lines stay.
- [x] **Converter page** live at `pages/convert.html` (page-scoped CSS, owner OK), indexed and in the sitemap, linked
      from install `#custom-luts`, the FAQ custom-LUT answers and luts/README.
- [x] `index.html` swept: the 0.3.0 home page.
- [x] `docs/OPEN-PROBLEMS.md` stale lines closed: #11 battery address and #7 power-on signal marked done (0.2.3),
      #12 restart test done (0.2.1), display section lists only what is open now.
- [x] Release-time checks: html.parser over every page, FAQ JSON-LD count = visible Q&A, `tools/check-icons.py`,
      `tools/build-footer.py --check` (now `tools/build-site.py --check`), no emoji / em dash.

## Hosting

- GitHub Pages, source = **GitHub Actions** (`.github/workflows/pages.yml`, since 2026-12-18): every push to `main`
  runs the checks, builds `site/` into `_site/` (every language) and deploys it. Built pages are never committed.
- Custom domain: none. HTTPS enforced.
- `index.html` is the home; the other root pages and the subpages under `pages/` share the header, footer, CSS and
  i18n. Published pages never move (their URLs are shared).

## Pages

| Page | Purpose | Status |
|---|---|---|
| `index.html` | Home (0.3.2): safety ribbon, the hero (What's new in 0.3.2, Explore themes, the layered theme picture), the scroll tour "How it works" (a real GX9 back turns flat; 5 steps ring the buttons and swap the screen; step dots are buttons, captions name the screen), "Is this your camera?" (real front + back photos), New in 0.3.2 (`#new032`), the "Since 0.3.1" showcase, "And more on the camera" carousel, "How LUXIX protects your camera", On real hardware (Gallery button), Open & free, credits | Live |
| `get-started.html` | Onboarding (rebuilt 2026-12-23): Is this your camera?, What LUXIX adds (stock 1.5 vs LUXIX table, `#compare`), How it works, Is it safe?, What you need, The install in 6 steps, Downloads (`#downloads`), one help line | Live |
| `install.html` | Install by task (2026-12-26): "What do you want to do?" and 6 buttons, one panel each - install from scratch (download, back-up, Step 3 OS tabs with `gx9_setpolicy.py`, flash, card files, controls), update, language, custom LUTs, go back or uninstall, camera will not start | Live |
| `documentation.html` | About the project (footer "About"): the GX9, why a community mod, what LUXIX is/does, how it loads, why the GX9 is harder (`#harder`), compatibility, licence | Live |
| `faq.html` | 30 public-safe Q&A (every language) with `FAQPage` structured data generated from them | Live |
| `changelog.html` | Every release and what changed (0.3.2 Latest, 0.2.3 Stable) | Live |
| `pages/guide.html` | The user guide, screen by screen | Live |
| `pages/languages.html` | Language packs: one tab per LUXIX version, each pack with its code, file, the version it is made for, the zip on the GitHub release and its SHA-256; Install a pack | Live (indexed since 0.3.2) |
| `pages/convert.html` | LUT converter (.cube to 8.3-named .CUB / .S5L, in the browser, with an estimated colour match) | Live |
| `pages/gallery.html` | Real GX9 photos, straight out of camera | Live |
| `pages/limitations.html` | Known issues, with status and fixed-in version | Live |
| `pages/safety.html` | Safety and anti-brick, incl. "How LUXIX protects your camera", Your way back, How we build and test | Live |
| `pages/contribute.html` | Ways to help and the public toolkits; "Other LUMIX bodies" (what carries over, try the public parts, read-only first steps, never put LUXIX files on another camera) | Live |
| `pages/tribute.html` | Tribute wall of everyone who helped | Live |

## What the site has

- **Design system**: one font, Be Vietnam Pro (headings and text; owner 2026-12-17), self-hosted in `assets/fonts/be-vietnam-pro/` (no Google Fonts request, so type survives where Google is blocked); CSS vars (`--bg #1c1712`, `--surface`, `--ink`, `--muted`,
  `--line`, `--brand #c98a52`, `--accent #e3a067`, `--radius 18px`); 3D "lip" buttons; radial glow; Lucide icons.
  Callouts/notes model Fotollection: full-border state boxes (red=danger, amber=warn, green=prep) + grid-aligned
  icons. In `assets/css/site.css`.
- **i18n**: English at `/`, German `/de/`, Spanish `/es/`, French `/fr/`, Italian `/it/`, Vietnamese `/vi/`, Russian `/ru/`, Ukrainian `/uk/`, Japanese `/ja/`, Simplified Chinese `/zh/`, built from `site/` by
  `tools/build-site.py` (one dictionary per page, every language; hreflang + sitemap alternates; JA / ZH use system
  CJK fonts, RU / UK the system sans - Be Vietnam Pro has no Cyrillic). The English home sends a first visit to the reader's saved or browser language; the menu choice and the
  install-guide OS tab are remembered in `localStorage`. Rules + glossary: `docs/LOCALIZATION.md`.
- **Navbar**: logo + Get Started + Install + Guide + Contribute + FAQ + Star + Sponsor + Coffee + the language menu (Gallery and
  Documentation in the footer). Collapses to a hamburger at <=860px; Coffee and the language button stay in the bar next to
  the hamburger (2026-12-19; Coffee is icon-only under 480 px), the menu panel keeps the links + Star + Sponsor.
  Coffee (and the FAQ's "Buy me a coffee", the Install / Changelog support line) opens a Stripe payment link where
  the visitor picks the amount; it replaced Ko-fi on 2026-12-20 to skip Ko-fi's fee. Key names stay `kofi` / `faq-kofi`.
  The same support box (callout, `kofi-line` + the Coffee button) also sits on the home page, after the
  "second life" story in A gift to the community (2026-12-20, after a look at how M-Film asks).
  On the home page only, `kofi-why` adds what a coffee pays for, with numbers as of 0.3.2: 12 firmware flashes on
  the maintainer's GX9, 34 test builds on the camera (numbered card swaps), over 260 hours in 21 days (clock hours
  with a commit, days counted from 2026-12-05). Sources: the private TALLY + git log; refresh the figures at each release.
  Every support box (home, Install Step 6, Changelog) ends with `kofi-pay` (site/_foot.js): the Stripe checkout
  shows the account name Fotollection, the maintainer's other project, so the box says so (owner 2026-12-20).
  The home and Changelog boxes also have a Star button (the nav's `nav-btn` + `star` key) next to Coffee (owner 2026-12-20).
  In A gift to the community the two story paragraphs and the support box share the prose column (max-width 46rem,
  736 px), so the box no longer sticks out past the text (owner 2026-12-20).
  Every other page ends with the same box (kofi-line + Coffee + Star + kofi-pay), just above the footer: it lives in
  site/assets/_footer.html between `support:start` / `support:end`; build-site.py drops it on the pages with their own
  ask (`SUPPORT_OWN` = home, Install, Changelog, FAQ) so no page asks twice (owner 2026-12-20).
- **Download count (home, 2026-12-19)**: under Get started, "N downloads" with a download icon (as Fotollection): the exact sum of every release asset download (downloads, not people - so never divided; owner 2026-12-20, it was / 3 before), written at build time, rebuilt daily.
- **SAFETY ribbon (home)**: one line on a wide screen; on a phone (<=620 px) the SAFETY badge and "Why" share row 1 with
  the close button and the notice runs full width on row 2 (2026-12-19).
- **Mobile**: responsive at <=820px (hero stacks), <=860px (nav collapses), <=480px (tighter, full-width buttons).
- **Home tour**: one sticky stage driven by a single CSS variable `--p` (scroll progress, set in a rAF loop by the
  page script); the camera tilts in 3D and turns flat, then 5 steps swap the screen image and ring the buttons. It
  runs only with JS, at >=900px and without `prefers-reduced-motion`; otherwise `.tour-static` shows the flat camera
  with numbered dots and the step list. Screen images after the first load on first scroll (`data-src`).
- **SEO / social**: per-page title/description/canonical/OG/Twitter/theme-color. `WebSite` JSON-LD on home,
  `SoftwareApplication` JSON-LD on home (0.3.2), `FAQPage` JSON-LD on the FAQ (generated from the visible Q&A, per language).
  `robots.txt` + a generated `sitemap.xml` (listed in the host root robots.txt of hoangphi01.github.io, the one crawlers read; 20 pages x 10 languages less the changelogs still mostly English = 192 URLs, with `xhtml:link` alternates); `hreflang` on every page.
- **Analytics**: GA4 tag `G-6S9X5DN7GL` on every page. The `dataLayer` queue (page view) runs in `<head>`; the gtag library is
  fetched only after the page's `load`, when the browser is idle (2026-12-19: it was the largest file and two long tasks on a phone).
- **Performance (2026-12-19)**: the sticky header has no `backdrop-filter` (97 % opaque bar instead; 94 % let scrolling text show through); fonts the first
  screen needs are preloaded and Lucide icons are drawn at build time (`tools/build-site.py`); the tour's `.cam-shadow`
  moves by `transform`, not `bottom`; Gallery / home real-hardware photos have 720 px webp + `srcset`.
- **Structure**: media under `site/assets/img/` (`banner-luxix.png` (the README banner and the og / twitter / JSON-LD preview image since 2026-12-23), `banner.png` (old, unreferenced), favicons, `v032/` the 0.3.2 Classic screens (home page and Guide; `v032/stage/` the tour's screen images, `hero-layers` the landing hero), `v030/stage/` the real front / back photos and the quick-switch and chip stage images, `v031/` and the rest of `v030/` kept for history, `themes/<id>/` and `xmas/` the theme screens, `gallery/`, `shots/`)
  and `demo/` (real GX9 photos); shared CSS/JS under `assets/css` + `assets/js` (Lucide icons self-hosted in
  `assets/js/icons.js`).
- **"Why the GX9 is harder" explainer** (About the project `documentation.html#harder`, mirrored in README): the concrete GX80-vs-GX9 difference
  at story level - GX80 one-click USB installer vs GX9's manual on-card unlock - no addresses or mechanism.
- **Install-flow diagram**: one 6-step flow in two renderings - a mermaid flowchart in the README, and an inline
  SVG on `install.html` (amber = the two irreversible steps), with an editable draw.io source at
  `docs/install-flow.drawio`. User-facing steps only.

## Honesty guardrails (keep)

- 0.3.2 is the latest release (0.2.3 stays the stable version): download + install guide are live; experimental; firmware flashing can brick
  a camera; at your own risk.
- GX9 only (MC282 / GX7 Mark III); explicitly NOT for GX80 / GX85 / GX7 Mark II.
- Not affiliated with / endorsed by Panasonic. No warranty.
- Screens show the real LUXIX interface; captions name the screen only.
- Licence: GPLv3. The starter code and the developer and contributor guides are public; the full source opens up in
  stages, for safety. Keep this wording consistent everywhere.
- Last official GX9 firmware fact: Version 1.5, July 2020.

## NEXT / TODO

- [ ] A tiny "watch / notify" call-to-action.
- [x] `pages/languages.html`: the Spanish row's SHA-256 (`data-sha256="LUXIX-0.3.2-lang-es-r1.zip"`) from the
      published `lang-es-r1` zip, 2026-12-26.
- [x] 0.3.1 sweep (film DETAIL screen + FINE-TUNE), 2026-12-19.
- [x] 0.3.2 sweep (the camera's menus in Vietnamese built in, Chinese and Japanese as language packs), 2026-12-26.
- [x] Download/release live (0.1.0 one-time firmware; card runtime 0.3.2 latest, 0.2.3 stable).
- [x] Gallery is real GX9 photos (`pages/gallery.html`).
- [x] Get Started + Install pages + OS tabs.

## Do NOT publish here (secrecy)

Firmware RAM addresses or hook sites; the loader/payload source and mechanism (how auto-run / the mount-hook
works); the AES/content key; anything from BLUEPRINT.md / the RE "how". The user-facing install METHOD
(service-mode entry, the policy-byte unlock via `gx9_setpolicy.py`, the flash) IS public post-launch in the
install guide - that was the 0.1.0 release decision. The RE internals stay private in the GX9-nova repo.
