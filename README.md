# Post-Drug Syndromes Research Library: release files

The versioned data releases behind
**[postdrugsyndrome.com/research](https://postdrugsyndrome.com/research/)**, an open research library on
post-finasteride syndrome (PFS), post-SSRI sexual dysfunction (PSSD) and post-retinoid syndrome.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24142337.svg)](https://doi.org/10.5281/zenodo.24142337)

Browse the library itself at [postdrugsyndrome.com/research](https://postdrugsyndrome.com/research/), where
every record is cross-linked, searchable and readable in context. This repository holds the machine-readable
releases those pages are built from.

## What a release contains

`releases/v1.64/` is the current release. Each one holds five files:

| File | What it is |
|---|---|
| `PFS-PSSD-Corpus-v1.64.json` | every record, with full structure |
| `PFS-PSSD-Corpus-v1.64.csv` | the same records, flattened, one row each |
| `PFS-PSSD-Post-Drug-Syndromes-Corpus-v1.64.md` | a readable edition |
| `PFS-PSSD-Corpus-v1.64-changes.json` | what changed since the previous release |
| `PFS-PSSD-Methodology-and-Schema-v1.64.md` | **read this first** |

**Start with the methodology and schema document.** It is generated from the release itself, so it cannot
drift from what the files hold. It covers the eight routes records entered the library by, what each
verification status means, the claim graph and its four stances, all 175 fields with how many records carry
each, and how to cite a single record.

v1.64 holds **825 records**: peer-reviewed papers, preprints and conference abstracts, regulatory documents,
videos and transcripts, patient-authored accounts, a 286-term glossary, a 57-event timeline, a mechanism
matrix rated separately for each syndrome, a body-systems review, medication and ICD-code tables, dataset and
registry listings, and a list of open questions.

Since v1.63 a release holds published and documentary sources only. Unpublished clinician commentary, 227
records that earlier releases carried, is kept in a separate supplement on the site and is not part of a
release or of the Zenodo deposit. Every record keeps the catalog number it had in v1.62, and the changes file
lists what moved. v1.62 was cut but never deposited, so it has no folder here.

## The claim graph

The part that makes this a library rather than a bibliography is `library_context_cites`: **1,841
hand-written links across 393 records**, each saying how one record bears on another.

| Stance | Links | Means |
|---|---:|---|
| `supports` | 711 | reports evidence consistent with the claim |
| `context` | 624 | background or precedent, not evidence either way |
| `qualifies` | 397 | narrows or complicates the claim without overturning it |
| `contradicts` | 109 | reports evidence against the claim |

Each is a judgment written as a record's "In the library" note is written, which is why the definitions are
published with every release and mapped onto the
[Citation Typing Ontology](http://purl.org/spar/cito/) so other tools can read them.

## The reference data

`reference/` holds material the site renders that the release files do not carry: 593 per-gene reference
pages, the 10 topic summaries, the primer, and `related.json`, a similarity index built from record
embeddings. These track the site rather than a frozen version, so they are not part of a release or of the
Zenodo deposit. The gene pages quote UniProt (CC BY 4.0) and NCBI Gene, attributed on each page.

## Using this with an AI assistant

The site publishes a short guide for language models at
[postdrugsyndrome.com/llms.txt](https://postdrugsyndrome.com/llms.txt): what the library is, which address to
fetch for what, and how to cite a record. Pointing an assistant at that file is the quickest start.

Which file to give it depends on how much it can read at once:

| To do this | Give it |
|---|---|
| understand the fields and labels | the methodology and schema document, about 30 KB |
| answer a question about a mechanism | a topic summary from `reference/topics/`, a few KB each, every claim cited |
| look up one record | `https://postdrugsyndrome.com/research/summary/records/{id}.json` |
| analyze everything with code | the JSON or the CSV, loaded by a script rather than pasted in |

The Markdown edition is about 2.5 MB, which is more than most assistants can read in one piece.

An instruction worth pasting in before you ask anything:

> Cite records by their id. Say what kind of source each one is and what its verification status says was
> checked. Keep the stance of every link between records (supports, qualifies, contradicts or context), and
> do not merge evidence across the three syndromes unless a record does. Summaries are the curator's
> paraphrase, not the source's words. This is a research library, not medical advice.

## Citing a release

Releases are immutable and versioned. Cite the one you used:

> Taverna, J. (2026). *Post-Drug Syndromes Research Library: a curated corpus on PFS, PSSD and post-retinoid
> syndrome (v1.64)* (Version 1.64) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25780913

`10.5281/zenodo.24142337` is the concept DOI and always resolves to the newest release, so cite it when the
version does not matter. Records keep their identifier across releases, so a single record can be cited as
the DOI plus its id, for example "10.5281/zenodo.24142337, record PFS-005".

Every release is archived on [Zenodo](https://doi.org/10.5281/zenodo.24142337) permanently. This repository
tracks recent releases; Zenodo is the archive of record.

## Usernames in the community records

Some records quote public forum threads. **Private individuals' usernames are replaced with
`[username removed]`.** Permalinks still resolve to the original threads, which carry their authors.

## License

The library's own writing and structure is **CC BY 4.0**. The papers and documents it describes, short
verbatim quotations kept as context, and material by named third parties remain with their authors. See
[LICENSE](LICENSE) for what each part covers.

## Not medical advice

Nothing here is a diagnosis, a treatment recommendation or dosing guidance. Statements by named clinicians
are their own hypotheses, attributed as such. Patient accounts are uncontrolled self-reports.

## Corrections

Found an error in a record, or a source that belongs in the library?
[Open an issue](../../issues), or use the
[suggestion form](https://postdrugsyndrome.com/research/submit/) on the site.
