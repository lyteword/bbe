# The Holy Bible: Bible in Basic English (BBE)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of the **Bible in Basic English (BBE)**, translated by Professor Samuel Henry Hooke in collaboration with C. K. Ogden's Orthological Institute (New Testament 1941; complete Bible 1949; 1965 Cambridge Press printing). Written using a deliberately restricted Basic English vocabulary—850 core words, 100 poetic words, and 50 special Bible words—to make Scripture accessible to learners and readers worldwide, this repository provides the complete 66-book Protestant canon (`1,189` chapters, `31,086` verses) organized verse-by-verse in UTF-8 Markdown with Hugo-compatible YAML front matter for reading, study, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Samuel Henry Hooke (1874–1968), with C. K. Ogden's Orthological Institute |
| **Composition Date** | 1949 (New Testament 1941; complete Bible 1949; 1965 printing) |
| **Original Language** | Basic British English (translated from Hebrew, Aramaic, and Greek) |
| **Edition / Translator** | Bible in Basic English (66-book Protestant canon; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** Samuel Henry Hooke, *The Bible in Basic English* (New Testament 1941; complete Bible, Cambridge: Cambridge University Press, 1949; 1965 Cambridge Press printing distributed in the United States without copyright notice).
* **Digital Facsimile / Upstream Corpus:** [eBible.org — Bible in Basic English (`engBBE`)](https://ebible.org/details.php?id=engBBE) (combined USFM, VPL/SQL, and plain-text distributions).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `engBBE` USFM, VPL/SQL, and plain-text distributions.
* **Spelling & Punctuation:** Simplified British English orthography (e.g., *behaviour*, *colour*, *honour*, *neighbour*, *plough*, *saviour*) drawn from the ~1,000-word Basic English vocabulary. Renders the divine name primarily as `The Lord` (`LORD` `4` occurrences; `Yahweh` `8` occurrences).
* **Pagination & Line Numbers:** Original print page numbers are not retained; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the 66-book Protestant canon (`31,086` verses). In line with the critical Greek text followed by the BBE, `16` traditional Textus Receptus verses are omitted from the main verse numbering (Matt 17:21, 18:11, 23:14; Mark 7:16, 9:44, 9:46, 11:26, 15:28; Luke 17:36, 23:17; John 5:4; Acts 8:37, 15:34, 24:7, 28:29; Rom 16:24).

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`, e.g., `# Psalm 23`, `# John 1`).
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ...), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    **¹** A Psalm. Of David. The Lord takes care of me as his sheep; I will not be without any good thing.

    **²** He makes a resting-place for me in the green fields: he is my guide by the quiet waters.
    ```

* **Annotations & Apparatus:**
  * Pure verse-per-paragraph Markdown: no footnotes (`[^1]`), italics (`*...*`), editorial square brackets (`[...]`), blockquotes (`>`), raw HTML tags, HTML entities, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: Bible in Basic English (Digital Edition). GitHub.
https://github.com/lyteword/bbe
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The Bible in Basic English is in the **Public Domain** in the United States:

  > The Bible In Basic English was printed in 1965 by Cambridge Press in England. Published without any copyright notice and distributed in America, this work fell immediatly and irretrievably into the Public Domain in the United States according to the UCC convention of that time. A call to Cambridge prior to placing this work in etext resulted in an admission of this fact.

* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
