# Nodemap Markdown — formatting guide

A nodemap is a document made of **nodes** and the **links between them**. Every node
carries four things: an `id`, a `title`, a `desc`, and a `link`. Two optional extras,
`type` and `cluster`, control how the renderer draws it.

You can author a map as JSON, but Markdown is the format meant for hands. Drop a `.md`
file onto `nodemap-engine.html` and it renders.

If you would rather not write any of it, switch the engine to **Build** mode and draw the
map instead: click to place nodes, click two nodes to link them, fill in the fields, then
export to either format. The syntax below is what that export produces.

---

## The shortest map that works

```markdown
## map

- Home (https://example.org/)
  > Where everything starts.
  - About (about.html)
  - Docs (docs/index.html)
    - Installing (docs/install.html)
```

Four nodes, three `contains` links, ids invented from the titles. Indentation did all
the structural work.

---

## The whole format

### Front matter

Optional. Must be the first thing in the file, fenced by `---`.

```markdown
---
title: Ethiopian Orthodox Tewahedo Church — Site Atlas
subtitle: www.ethiopianorthodox.org, crawled 13 August 2026
base: https://www.ethiopianorthodox.org/
---
```

| Key | Effect |
| --- | --- |
| `title` | Shown in the masthead and used for export filenames. |
| `subtitle` | Small grey line beside the title. Good for a date or a source. |
| `base` | Prefix for every relative link in the file. Saves enormous repetition. |

Unknown keys are ignored, so you can keep your own notes up there.

### Sections

Headings switch the parser between two modes. Only the first word matters, and case
is ignored.

| Heading contains | Mode |
| --- | --- |
| `pigments`, `clusters`, `palette`, `legend` | cluster declarations |
| `map`, `nodes`, `outline`, `tree` | the node list |
| anything else | ignored — free space for prose |

That last row is the useful one: you can write as much commentary as you like under
`## notes` or `## sources` and the parser walks straight past it.

The flip side: **node lines only count under a `map` heading.** A list of nodes sitting
at the top of a file with no heading above it parses to nothing.

### Cluster lines

```markdown
## pigments

- music      #C13D34  Church music
- liturgy    #C9690C  Liturgy & Anaphoras
- reference  #006A66  Reference library
```

`- <id>  [#hex]  [label]`. The colour and the label are both optional; an id on its own
is legal and gets a grey default. Colour is the renderer's only encoding of cluster
membership, and it is the one place colour is used at all — the interface chrome is
deliberately achromatic so nothing competes with your categories. Pick hues that are
distinguishable at small sizes; the shipped atlas uses a 17-step OKLCH scale at roughly
even lightness and chroma.

If you skip the section entirely, clusters are invented from whatever `@names` appear
on your nodes and given colours from a fallback palette.

### Node lines

```markdown
## map

- [zematarik] የዜማ መጽሐፍት — Liturgy and chant {page} (amharic/yezemametsheft/tarik.html) @liturgy
```

Everything except the title is optional:

| Token | Meaning | Default |
| --- | --- | --- |
| `[id]` | Explicit id. Use it whenever something else links here. | slug of the title |
| `{type}` | Node kind. Any word. | `page` |
| `(link)` | URL. Relative ones resolve against `base`. | none |
| `@cluster` | Cluster id. Put it last on the line. | `default` |

The ordinary Markdown link form works too, when it is the whole title:

```markdown
## map

- [Church Music](churchmusic/ecclesia.html) {page} @music
```

Duplicate ids get a numeric suffix rather than clobbering each other, so a careless
copy-paste degrades instead of silently losing a node.

### Notes

A line beginning `>` is the node's `desc`. Long notes wrap onto further-indented lines
with no marker:

```markdown
## map

- [archive] Archives (archive.html) {page} @archive
  > A four-column article archive. Roughly forty title graphics are present
    with no link behind them — articles announced but never uploaded.
```

Both lines land in one `desc`. Blank lines end the note.

### Extra links

Indentation gives you a tree. Real documents are not trees, so:

```markdown
## map

- [holybooks] Ecclesiastical books (amharic/holybooks/...) @books
  -> reference
  -> zematarik | see-also
  <- portal-english
```

- `->` or `=>` — a link **from** this node **to** the target.
- `<-` — a link **from** the source **to** this node.
- `| kind` — name the relationship. Defaults to `links-to`.

Targets are ids. A link pointing at an id that does not exist is dropped rather than
breaking the file, so you can sketch forward references and clean up later.

---

## What the renderer does with `type`

Any string is accepted. Six get special drawing; everything else becomes a small dot.

| Type | Drawn as |
| --- | --- |
| `portal` | large circle |
| `page` | medium circle |
| `section`, `collection` | squared plaque — a bound quire |
| `external` | lozenge |
| `gap` | hollow circle, dashed red outline — for things that should exist and don't |
| anything else | small dot |

`gap` is worth knowing about. It lets you record an absence as a first-class node,
which is how this atlas represents the forty archive articles that were announced but
never uploaded.

## What the renderer does with link `kind`

| Kind | Drawn as |
| --- | --- |
| `contains` | solid hairline, ink |
| `sibling-language` | dotted, saffron |
| anything else | dashed, indigo |

Indented nesting produces `contains` automatically. You rarely write it by hand.

---

## Gotchas

**A title ending in parentheses.** The link is the trailing `(...)`, so
`- The Bible (complete) {pdf} (thebible.pdf)` works — "complete" is kept in the title
because it doesn't look like a link, and `thebible.pdf` is taken because it does.
"Looks like a link" means: empty, or starts with `#` / `//` / a scheme, or contains `/`,
or ends in a 2–5 character extension. A title ending in something like `(Vol. 2)` would
be misread; give that node an explicit `(link)` or reword it.

**An `@` inside a URL.** `@cluster` is read from the end of the line first, so
`(https://youtube.com/@channel/videos) @media` resolves correctly. Keep `@cluster` last
and you will never hit this.

**Where an edge line attaches.** To the node that encloses it *by indentation*, not to
the node written above it. So an `->` line at the same indentation as a node's children
belongs to the parent, exactly as those children do.

**Tabs.** Counted as two spaces. Don't mix them with spaces in one file.

**Spaces in URLs.** Percent-encode them (`my%20file.html`). Unencoded spaces mostly
work, but they defeat the link-shape test in some positions.

---

## JSON, for generated maps

Same model, no ambiguity. This is what `export → json` produces and what a script
should emit.

```json
{
  "format": "nodemap/1",
  "title": "Site Atlas",
  "subtitle": "crawled 13 August 2026",
  "base": "https://example.org/",
  "clusters": [{ "id": "music", "label": "Church music", "color": "#B33A2B" }],
  "types": ["portal", "page", "collection", "pdf"],
  "nodes": [
    {
      "id": "root",
      "title": "example.org",
      "desc": "Where everything starts.",
      "link": "https://example.org/",
      "type": "page",
      "cluster": "site",
      "x": 0,
      "y": 0
    }
  ],
  "edges": [{ "from": "root", "to": "music", "kind": "contains" }]
}
```

Nodes may also carry optional numeric `x` and `y`. When every node has them, the engine
treats the map as hand-placed and renders it exactly as drawn instead of running a layout.
Build mode always writes them; the Markdown format deliberately does not carry positions,
so a map exported as `.md` is re-laid-out on load.

`name` is accepted as an alias for `title`, `url` for `link`, `description` for `desc`,
and `links` / `source` / `target` for `edges` / `from` / `to` — so most graph JSON from
other tools loads without conversion.

The two formats round-trip: this atlas parses from Markdown to exactly the 848 nodes and
934 edges of its JSON, with no field drift.

---

## A worked fragment

```markdown
---
title: Church music
base: https://www.ethiopianorthodox.org/
---

## pigments

- music    #C13D34  Church music
- liturgy  #C9690C  Liturgy & Anaphoras

## map

- [churchmusic] Church Music — ዜማ {page} (churchmusic/ecclesia.html) @music
  > Top-level music hub, reachable from every page's nav bar.
  -> zematarik | see-also
  - [cm-mahlet] ማኅሌተ ያሬድ — The Hymns of St Yared {page} (churchmusic/maheleteyared.html) @music
    > Full night-vigil recordings from named Addis Ababa churches, filed by
      campaign year. Individual services run 2–7 hours.
    - [mahlete-2014] ማኅሌት — Campaign 2014 {collection} @music
      > Folder: churchmusic/mahlete yared Ethiopia 2014/ · approx. 130 files
  - [cm-docs] Music scholarship and Synod rulings {collection} @music
    - Synod decision on musical instruments {pdf} (churchmusic/musicrelateddoc/synodos%202.pdf) @music

## notes

Everything under this heading is ignored by the parser. Keep your sources here.
```

## Reference card

```
---                       front matter opens
title: …  subtitle: …  base: …
---
## pigments               cluster section
- id  #hex  Label
## map                    node section
- [id] Title {type} (link) @cluster
  > note, wrapping onto
    indented lines
  -> target | kind        outgoing link
  <- source | kind        incoming link
  - nested node           becomes a contains link
## anything else          ignored
```


---

## Building one without writing syntax

Build mode in `nodemap-engine.html` is the visual equivalent of everything above.

| Tool | What it does |
| --- | --- |
| Select | Click a node to edit it; drag to move it. Double-click empty space to add. |
| Add node | Click anywhere to drop a new node there. |
| Connect | Click the source, then the target. Esc cancels a half-made link. |
| Delete | Click a node or a link to remove it. |

The right panel edits the selected node's title, note, link, kind, section and id, and
lists its links with a remove button on each. The left panel edits the map's title,
subtitle and base URL, and manages sections — add one, rename it, or change its colour
with the swatch, which updates the graph immediately.

Everything is undoable with the Undo button or Ctrl/Cmd-Z, and Delete removes the
selected node. **Nothing is saved anywhere**: the map lives in the page until you press
Export JSON or Export Markdown, so export before you close the tab. Import file loads a
map back in to keep working on it.
