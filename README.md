# ORUK-Documentation

Plain-English documentation for the Open Referral UK (ORUK) service classification and search
work, written in DITA with SVG diagrams and published with the DITA Open Toolkit and the
[GOV.UK DITA plugin](https://github.com/iStandUK/govuk-dita-plugin) in iStandUK branding.

## What is here

| Path | Contents |
|---|---|
| `finding-services-by-meaning.ditamap` | Bookmap for the guide *Finding local services by what they mean* |
| `executive-summary.ditamap` | Bookmap for the executive summary: the aim, the problem and the dimensions, reusing the guide's topics |
| `keys.ditamap` | Key definitions for the glossary entries |
| `keys-summary.ditamap` | Glossary keys for the executive summary only |
| `topics/` | One topic per matter (concept and reference topics) |
| `glossary/` | One `glossentry` per term |
| `images/` | SVG diagrams, in the iStandUK palette |
| `theme/` | Publisher stylesheet and logo that brand the print document and PDF |
| `build.ps1`, `build.sh` | Build the website, print document and PDF into `out/` |
| `service-classification.ditamap` | Bookmap for the **draft service classification**: every category a concept topic, grouped by dimension, with the needs, the needs-test results and the method (generated, see below) |
| `classification/` | The draft classification's topics, subject-scheme maps (the SKOS), keys and two hand-written pages (generated, see below) |
| `build-classification.ps1` | Builds the draft classification as a website, print document and SKOS files (and a PDF when the generator is available) |
| `maintenance/REFRESHING.md` | How to bring the guide up to date as the work progresses |

The guide explains the work in [oruk-harvest](https://github.com/iStandUK/oruk-harvest),
[oruk-service-taxonomy](https://github.com/iStandUK/oruk-service-taxonomy),
[oruk-enrich](https://github.com/iStandUK/oruk-enrich) and
[oruk-semantic-search](https://github.com/iStandUK/oruk-semantic-search) for readers with no
background in language models, embeddings or vector databases. It was first written as
`docs/oruk-taxonomy-explained.md` in oruk-service-taxonomy; this repository is now its source.

## Building

You need:

- Java 17 or later
- DITA-OT 4.4.1 or later
- the `org.istanduk.gov-uk` plugin, version 1.4 or later, installed in that toolkit
- [DesignSystemPDF](https://github.com/iStandUK/govuk-dita-plugin/tree/dev/designsystempdf)
  on the `PATH`, for the PDF. Without it the build still writes the website and `print.html`.

To install the plugin from a local checkout of its `dev` branch (here `..\DITA-OT`):

```powershell
cd ..\DITA-OT\org.istanduk.gov-uk
Compress-Archive -Path * -DestinationPath $env:TEMP\govuk-plugin.zip -Force
& $env:USERPROFILE\tools\dita-ot-4.4.1\bin\dita.bat uninstall org.istanduk.gov-uk
& $env:USERPROFILE\tools\dita-ot-4.4.1\bin\dita.bat install $env:TEMP\govuk-plugin.zip
```

Then build:

```powershell
.\build.ps1
```

The output is in `out/`: `index.html` (website), `print.html` (print document) and
`finding-services-by-meaning.pdf`.

To build the executive summary instead, into its own folder:

```powershell
.\build.ps1 -Map executive-summary.ditamap -Out out\summary
```

## The draft service classification (a demonstrator)

`service-classification.ditamap` publishes the classification that the pilot pipeline discovered from real
directory data, as **a draft for people to review**. It is not a release: the names are model-made, and a person has
made only the decisions recorded in the register of categories (merges, withdrawals, renames, and "is a kind of" and
"overlaps" links). The identifiers (`st-0042`, `wf-0042`, `el-0042`) are the register's: they survive renaming and
re-clustering, but are not yet for use outside the project because no version has been released.

- **Every category is a concept topic** (`classification/service-type/`, `audience/`, `eligibility/`): name,
  one-sentence definition, what belongs, what does not (each linking to the category it belongs in), how people ask
  for it, its group, the categories a person has linked it to, the needs that point at it, the decisions made about
  it, and the evidence and review flags. `classification/review/decisions.dita` lists every decision.
- **The map follows the hierarchy**: a part for each dimension, a chapter for each group, the categories beneath
  it. It also carries the needs (each a concept that links to its categories and back), the needs-test results,
  the review queue, and the method, reusing the guide's own topics. Each category lists the categories the model's
  draft says are easily confused with it. These are on the pages, not in a `reltable`: plugin 1.5 publishes every
  `reltable` row as `skos:related`, and no person has made these links.
- **Diagrams.** Each dimension's overview shows its groups as a fan (`<dimension>/*-overview-fan.svg`), and each group's
  page shows the group as a tree (`<dimension>/*-tree.svg`), with the decided "is a kind of" and "overlaps" links under
  each category. They are static SVG, with no script, written by oruk-enrich's `extract/export_svg.py`. Every group and
  category in them is a link to its page. A topic pulls the SVG in with `<svgref>`, and the plugin places it in the page,
  so the links work and can be reached by keyboard. In the print document the plugin points the same links at the
  categories in the document.
- **Cross-references are keyrefs throughout.** `classification/schemes/*.ditamap` are DITA subject schemes: they
  define a key for every group and category (pointing at its topic) and carry the hierarchy.
- **SKOS.** The build's `govuk.skos` switch turns each subject scheme into `vocab/<dimension>.ttl` and `.jsonld`
  (a `skos:ConceptScheme`; groups are top concepts; categories are narrower concepts with label, definition and
  notation). Every group and category states its address (`<site>/vocab/<dimension>.ttl#<key>`), so plugin 1.5
  does not move it to the page's address. With plugin 1.5 or later the files also have the links a person decided:
  "is a kind of" as `skos:broader` and `skos:narrower` (through this publication's own mapping table,
  `classification/skos-tables.xml`, passed as `govuk.metadata.tables`) and "overlaps" as `skos:related`, both stated
  on the categories in the subject schemes; and the "how people might ask" phrases as `skos:hiddenLabel`
  (`govuk.skos.keywords=hidden`). Plugin 1.4 leaves these out. See `classification/machine-readable.dita`.

Everything under `classification/` except `how-to-read.dita` and `machine-readable.dita`, and the bookmap, is
**generated; do not edit it by hand.** Regenerate it from a pilot run's folder and its register with the exporter in
oruk-enrich:

```powershell
python ..\oruk-enrich\extract\export_dita.py --pilot-dir <oruk-data\pilot-5> --register <oruk-data\pilot-5\register> --out . --date 2026-12-08 --site-url https://<where the site will be published>/classification/
.\build-classification.ps1 -SiteUrl https://<where the site will be published>/
```

`-SiteUrl` defaults to where the website is published (see *The website*), so a local build gives the same SKOS
identifiers as the published one, and the print document and PDF print that address as "available at". For a copy
that should not claim an address, build with `-SiteUrl ""` (no SKOS, no page metadata, no address). The build needs
plugin 1.4 or later (the SKOS switch arrived in 1.4), and 1.5 or later for the decided links and the search phrases
in the SKOS. The exporter's `--site-url` and the build's `-SiteUrl` must be the same address, because the subject
schemes state each concept's address. Without DesignSystemPDF it writes the website, `print.html` and
the SKOS files but no PDF; pass its launcher with `-PdfCmd`. The PDF (tagged PDF/UA, with an outline and
page-numbered cross-references) carries the standard document properties only; it does not embed the SKOS.

## The website

The documentation is published at **https://istanduk.github.io/oruk-documentation/** on GitHub Pages, from the `out/`
folder that the workflow `.github/workflows/pages.yml` builds on every push to `main` (and by hand from the Actions tab).

| Path | Content |
|---|---|
| `/` | A landing page (`site/index.html`) |
| `/guide/` | The guide, with its print document and PDF |
| `/summary/` | The executive summary, with its print document and PDF |
| `/classification/` | The draft service classification, with its print document, PDF and the SKOS files in `vocab/` |

The workflow downloads DITA-OT, the GOV.UK DITA plugin and DesignSystemPDF at pinned versions and checks each against
its SHA-256 before using it. Until plugin 1.5.0 is released, the plugin is instead the 1.5 candidate: its repository's
`dev` branch at the commit in `PLUGIN_COMMIT`, fetched by its full id and zipped as a release would be. When 1.5.0 is
released, set `PLUGIN_VERSION` to it and `PLUGIN_COMMIT` to `""`. The workflow fails if the built SKOS lacks the
decided links. `out/` is not committed: it is built in CI, and a local `build.ps1` or
`build-classification.ps1` writes the same kind of output into the same folder. Locally the guide builds into
`out/` itself rather than `out/guide/`. To change the versions, edit the `env` block of the workflow. GitHub Pages must
be set to **GitHub Actions** as its source (Settings, Pages).

## Branding

- `govuk.branding=istanduk` gives the website the iStandUK masthead, logo and colours.
- The plugin leaves the print document plain, so `theme/istanduk-print.css` is passed as
  `args.css`. It puts the logo on the cover at the guideline's A4 width (75 mm) and sets
  headings, links and table headers in brand blue (`#003888`).
- `theme/assets/brand/istanduk-logo.svg` is the outlined logo shipped with the plugin.
- No brand font is bundled. The PDF uses DesignSystemPDF's bundled Noto Sans unless you supply
  licensed TrueType fonts (for example Arial) with `-Dgovuk.pdf.fonts=<folder>`.

## Writing conventions

- One matter per topic. If a topic needs a second heading, it is probably two topics.
- Every topic has a `shortdesc`; it is the lead paragraph in print and is weighted in search.
- Plain English for a professional reader with no AI background: explain a term on first use
  and add it to `glossary/`.
- Diagrams are hand-written SVG, 900 units wide, using Arial and the palette in
  `theme/istanduk-print.css`. Use `orient="auto"` on arrow markers and `font-weight="bold"`;
  the PDF renderer does not accept `auto-start-reverse` or numeric weights such as `600`.
- Write quotation marks as characters (“ ”), not with the `q` element, which prints without
  marks in the PDF.
