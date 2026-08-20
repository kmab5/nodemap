# www.ethiopianorthodox.org — what's on the site

Crawled 13 August 2026. The site's own footer reports it was last updated 5 August 2026,
so this is a current snapshot rather than an archive.

---

## The short version

This is a 23-year-old hand-built HTML site that functions as the largest free digital
library of Ethiopian Orthodox Tewahedo material on the open web. It is not a modern CMS.
It is a few hundred hand-written pages whose real payload is **roughly 550 individually
linked PDFs and several thousand audio files**, organised by table layout and by folder
name rather than by any database.

The map holds **848 nodes and 934 links** across 17 thematic clusters, with 756 on-site
URLs spread over 113 directories, plus 77 folder-level collection nodes standing in for
another ~3,350 media files that would be pointless to list one by one.

| | |
| --- | --- |
| Pages crawled | 30 (29 served, 1 returned 404) |
| Nodes mapped | 848 |
| Links between them | 934 — 847 containment, 67 cross-reference, 20 language-sibling |
| Clusters | 17 |
| On-site URLs captured | 756, across 113 directories |
| Off-site URLs captured | 13 individually, plus 8 grouped directories of ~110 more |
| Nodes with no URL | 79 — hubs, collections, and one recorded absence |
| Maximum depth | 5 |

By file type, among individually captured URLs: **551 PDF**, 131 HTML, 61 MP3, 6 WAV,
5 WMA, 1 M4A, 1 PNG. That PDF-to-everything-else ratio is the single most important fact
about this site.

---

## How it is actually organised

Five language portals sit side by side at the top — Amharic, English, French, German,
Oriental — and every page carries the same ten-item navigation bar. But the portals are
very unequal. Amharic is the real site. English is a well-made but much smaller parallel
edition. French and German are thin. Oriental is a placeholder.

The Amharic portal fans out into fifteen thematic sections. Four of them carry most of
the weight:

**The reference library** (`reference.html`) is the largest single page — a three-column
table of roughly two hundred scanned books. It is reachable from all five portals and it
duplicates a lot of what the holy-books and archive sections also link. `amharic/holybooks/`
alone holds 168 individually linked files.

**The scriptural corpus** is complete and split by book. `amharic/holybooks/orit/` has the
Pentateuch and historical books, `orit/nebiat/` the 27 prophets and later histories, and
`deutrocanonical/` the 20 books the Ethiopic canon keeps that most others dropped —
including Enoch, Jubilees, Ezra Sutuel, 1–3 Meqabyan and Susanna, most in parallel
Geʽez/Amharic. The English `canonical/books.html` page carries the full 46 + 35 = 81
book list and the Sinodos and Didascalia canon law as prose.

**The liturgy section** (`amharic/yezemametsheft/tarik.html`) is the most structurally
interesting page on the site: a matrix of the fourteen Anaphoras against four languages
(Geʽez/Amharic, English, French, German) and two seasons (ordinary days, Fasika to
Pentecost). Many cells are filled; many are still empty placeholders. The filled ones are
slide-ready parallel-text PDFs meant for use inside the church during the service.

**The recorded liturgy** turned out to be a properly catalogued collection rather than a
loose pile. `churchmusic/liturgy.html` is a provenance table: recording church, country,
which Anaphora, chant mode and year. It runs from 1950s Ethiopia through Washington DC
and England parishes to a 2008 Christmas liturgy, with one recording frankly labelled
ምንጩ ያልታወቀ, "source unknown". The English-language liturgy page adds the Lord's Prayer
and Hail Mary as WAV files in Geʽez, Amharic and English side by side, each with a
trilingual PDF.

**The music archive** is where the file count explodes. `churchmusic/maheleteyared.html`
indexes full night-vigil Mahlete Yared recordings from named Addis Ababa churches, filed
by recording campaign — 2014, 2015, 2016, June 2022, November 2022, 2024. Individual
services run two to seven hours and are split into numbered MP3 segments, each paired
with a YouTube link. One 2024 recording is also offered as a single continuous 5½-hour
file.

Beyond those: a periodical run from 1938 to 2000 across eleven titles (Zena Betekirstian,
Tinsae, Maedot, Lisane Tewahedo, Felege Tibeb and others); a six-column sermon wall
grouped by ten named preachers; a four-column article archive; the traditional
qolo/abnet school curriculum; Sunday-school and children's material; feast theology
joined to the Ethiopian computus (Abušakər, Baḥrä Ḥasab, the Synaxarium); and a full
annual lectionary in both Gregorian months and the thirteen Ethiopian months.

One nice detail worth naming: a single article, *Emperor Menelik and the Italians*, exists
in eight versions — Amharic, English, French, German, Italian, Swedish, Russian, Hebrew —
plus an audio reading.

---

## Things that are broken, missing, or awkward

These are findings, not complaints. If you're planning to mirror or rebuild this, they
are the parts that will bite.

**A 404 in the main navigation.** `english/miscellaneous/topics.html` is linked from the
English portal's eight-item index and returns a 404. I tested it directly.

**A placeholder in every nav bar.** `oriental/orient.html` appears in the header of every
page on the site and its entire body reads "Coming soon."

**The photo gallery is unreachable.** `gallery/photo.html` contains exactly one thing: an
image, `gallery/maingallery.jpg`, used as a client-side image map. The individual
photograph pages are only reachable by clicking regions of that JPEG, so they cannot be
enumerated from the HTML at all. Anything in the gallery beyond that one file is invisible
to a crawler. Two PDFs in `gallery/todaysphoto/` are visible only because the reference
page happens to link them.

**Roughly forty articles announced but never uploaded.** `archive.html` contains about
forty title graphics with no `href` behind them — Amharic pieces on ንስሐ, ቁርአን, ምንኩሴ በኢትዮጵያ,
መንፈሳዊ ኩራት and others, plus English column entries "What is grace?", "Advent",
"Triumphant", "Purification feast", "The new Gnostics", "First week Lent", "Second week
Lent" and "Five week Lent". I've recorded this as a single `gap` node rather than
pretending the articles exist.

**A dead navigation slot.** `forum/discussion.html` is present as an empty anchor beside
the Video link in every nav bar.

**Pages reachable only through invisible links.** `10mins.html` and
`firstfromtemplate.html` are linked from bare `.` characters and empty anchors in footers.
They're live but effectively hidden.

**Duplicate and typo'd paths for the same content.** `churchmusic/litugy.html` (sic) and
`churchmusic/liturgy.html`; `churchmusic/goodfriday.html` and `passionfriday.html`;
`churchmusic/begenawezelesegna/traditional.html` and `churchmusic/traditional.html`. The
home page also splits one link across two targets, sending most of a heading to
`amharic/yezemametsheft/tarik.html` and its final character to
`yezemametsheft/tarik.html` — a root-relative variant of the same path that I was not
able to fetch to confirm either way. Worth testing if you mirror the site.

**Legacy audio formats.** Alongside MP3 the sermon and music sections still serve `.wma`,
`.asx`, `.asf`, `.wax` and `.rm`. The `.asx`/`.wax` files are Windows Media playlist
wrappers and the `.rm` is RealAudio; none of these play in a modern browser without help.

**All headings are images.** The site sets its Amharic titles as GIFs rather than text —
several thousand of them across `images/`, `reference books title/`,
`amharic/archivee/archivetitles/`, `biography/refbookstitles/` and a dozen similar
folders. Two consequences: none of the section titles are machine-readable or searchable,
and the `alt` text is almost universally the string "beide mariam ejigu retta" (the
compiler's name) rather than a description. Every Amharic title in my map had to be read
off the linked filename and the surrounding context, then translated, by hand.

**Spaces in filenames, everywhere.** `amharic/newspapers and magazines.html`,
`Mahelete yared from various churches_November 2022/`, `gibre himamamt/` (sic). Any
mirroring script needs to percent-encode carefully.

**Inconsistent periodical numbering.** The magazine runs are partial. Tinsae jumps from
issue 29 to 32, 65 to 67, 94 to 103. Presenting these as complete runs would misrepresent
the archive, so my collection nodes describe them as partial with approximate counts.

---

## What I did not enumerate individually, and why

Two areas are mapped as folder-level collections rather than one node per file.

**Audio.** The Mahlete Yared archive alone is several hundred MP3s: seven recording
campaigns, dozens of churches, each service split into five to fourteen numbered segments
with near-identical filenames like `001-2014-02-27 16_48_32.mp3`. Listing every one would
have produced thousands of nodes carrying no information beyond a sequence number and
would have buried the structure the map exists to show. Each collection node instead
records the folder path, the churches or feasts covered, and an approximate file count.
The same applies to the sermon folders under `amharic/sibket/`.

**Image furniture.** The several thousand title GIFs described above are one collection
node. They matter as a fact about the site, not as 2,500 separate destinations.

Everything else — every PDF, every HTML page, every individually meaningful audio file I
encountered — is its own node with its own URL.

---

## What is still not expanded

This pass opened the recorded-liturgy, choir-index and English-liturgy pages, which is
where the largest block of new files came from. The following pages are in the map with
correct URLs and descriptions but have not had their own children enumerated. Each is a
hub whose contents are further audio or PDFs:

- the nine choir pages under `churchmusic/` — `kiber zebegna/musicalband.html`,
  `mtsehaye/birhanu.html`, `kinetibebe/number1.html`, `meserethaimanot/london.html`,
  `seattle/gabriel.html`, `haimnoteabewu/la.html`, `hamerenoh/berkley.html`,
  `mahebereselam/stmaryla.html`, `kmelaku/bichayen.html`
- `churchmusic/horologium.html`, `eveningprayer.html`, `passionfriday.html`,
  `traditional.html`, `instrumental/organ.html`, `mezmuretewhedo/series.html`,
  `zema timehert bet/zema timhert bet.html`
- the Geʽez-lesson pages under `amharic/yeqolotbet/yeqaltimeheret/`, plus
  `kidasetimheret.html`, `serawitemelaeket.html`, `annualmisbak.html`, `wudasemarzema.html`
- `amharic/holybooks/` commentary and dictionary pages: `old testament commentary
  books.html`, `gospel commentary.html`, `metsahefete hadisat sosetu.html`,
  `metsehafesenkesar.html`, `metsehafkidus/dictionary.html`, `haimanote/abewu.html`,
  `sunday.html`
- the English prose chapters under `english/ethiopian/` and `english/dogma/`, and the
  French and German section pages — these are article text rather than file indexes, so
  expanding them adds anchors, not documents

A crawler with unrestricted fetch access would close this out in one more pass. I hit a
per-session limit on how many new URLs I could pull, so I spent the remaining budget on
the pages that hold files rather than on the pages that hold prose.

## Confidence and coverage

I crawled outward from the root through every hub the navigation exposes, and every URL in
the map came from actual HTML I fetched. Nothing is guessed or reconstructed from a
pattern.

The honest limits:

- **The pages listed under "What is still not expanded" have not had their children
  enumerated.** They are in the map with correct URLs; the real file count behind them is
  higher than what is listed here.
- **The gallery is a genuine blind spot**, for the image-map reason above.
- **Amharic titles are my translations.** Where a filename and context made the sense
  clear I've given both scripts, e.g. `ግብረ ሕማማት — Gəbrä Ḥəmamat (Passion week lectionary)`.
  A native reader should check these; the URLs are exact either way.
- **I did not verify that every one of the 689 URLs resolves.** They are transcribed
  exactly from the site's own markup, so they are as accurate as the site is — and the
  duplicate-path section above shows the site itself is not perfectly accurate.

---

## Files in this set

| File | What it is |
| --- | --- |
| `nodemap-engine.html` | The renderer, plus a Build mode for drawing new maps. Self-contained, atlas embedded, opens in any browser. |
| `eotc-atlas.json` | The map as data, `nodemap/1` format. This is the import. |
| `eotc-atlas.md` | The same map in nodemap Markdown, hand-editable. |
| `NODEMAP-MD-GUIDE.md` | The Markdown format spec. |
| `EOTC-SITE-REPORT.md` | This report. |

The JSON and the Markdown are interchangeable: the Markdown parses back to exactly 848
nodes and 934 edges with no field drift, verified both in Node and inside the running
page.
