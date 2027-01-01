# Bible versions as JSON

15 versions of the Bible in 6 languages, one entry per verse. Only versions that may be shared freely are here.

| File in `bibles/` | Version | Language | May be shared because | Comes from |
|---|---|---|---|---|
| `kjv.json` | King James Version | English | Public domain (Crown rights in the UK) | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `asv.json` | American Standard Version (1901) | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `web.json` | World English Bible | English | Public domain | [eBible.org](https://ebible.org), unchanged |
| `bsb.json` | Berean Standard Bible | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `bbe.json` | Bible in Basic English | English | Public domain in the United States | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `leb.json` | Lexham English Bible | English | [free to give away](https://lexhampress.com/LEB-License) | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `gnv.json` | Geneva Bible (1599, old spelling) | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `rv.json` | Revised Version (1885) | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `ylt.json` | Young's Literal Translation (1898) | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `darby.json` | Darby Translation (1890) | English | Public domain | [thiagobodruk/bible](https://github.com/thiagobodruk/bible) |
| `akna.json` | Biblica® Open Akuapem Twi Contemporary Bible™ | Akuapem Twi | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [eBible.org](https://ebible.org), unchanged |
| `asna.json` | Biblica® Open Asante Twi Contemporary Bible™ | Asante Twi | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [eBible.org](https://ebible.org), unchanged |
| `ewe.json` | Biblica® Open Ewe Contemporary Scriptures™ | Ewe | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [eBible.org](https://ebible.org), unchanged |
| `hausa.json` | Biblica® Open Hausa Contemporary Bible™ | Hausa | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [eBible.org](https://ebible.org), unchanged |
| `yoruba.json` | Biblica® Open Yoruba Contemporary Bible™ | Yoruba | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [eBible.org](https://ebible.org), unchanged |

## The files

Each file is one list, in Bible order:

```json
{"version": "KJV", "book": "John", "book_number": 43, "chapter": 3, "verse": 16, "reference": "John 3:16", "text": "For God so loved the world, ..."}
```

- `book` and `reference` are in English in every file, so verses can be matched between versions.
- `title` is the title of a psalm, and `note` says why a verse is empty: most often the edition prints it together with
  the one before.
- `versions.json` lists every file with its full name, language, licence and copyright line.

## Where the texts come from

**Nine versions are from [thiagobodruk/bible](https://github.com/thiagobodruk/bible)** by Thiago Bodruk: KJV, ASV, BSB, BBE, LEB,
GNV, RV, YLT and DARBY. Thank you! Its files and tools are under the [MIT licence](LICENSE-thiagobodruk-bible.txt). What was
changed here:

- one entry per verse, with the book's name and number, instead of lists inside lists
- psalm titles moved out of the verses, and labels, headings and margin notes removed
- misprints put right from other copies of the same edition; they are listed in [CHANGES.md](CHANGES.md), except for the smallest

**Six versions are from [eBible.org](https://ebible.org)**, and not a letter of them is changed: WEB, AKNA, ASNA, EWE, HAUSA and YORUBA.

## Notices

The Twi, Ewe, Hausa and Yoruba versions are made available by Biblica, Inc. under the Creative Commons
Attribution-ShareAlike 4.0 International License. You may copy and share them unmodified as long as the Biblica® trademark
stays. If you change them, remove the trademark, say what you changed, keep the same licence, and add: "The original work by
Biblica, Inc. is available for free at www.biblica.com and open.bible."

- **Biblica® Open Akuapem Twi Contemporary Bible™**: © 1996, 2020 Biblica, Inc. “Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.
- **Biblica® Open Asante Twi Contemporary Bible™**: © 1996, 2020 Biblica, Inc. “Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.
- **Biblica® Open Ewe Contemporary Scriptures™**: © 1988, 2006, 2020 Biblica, Inc. “Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.
- **Biblica® Open Hausa Contemporary Bible™**: © 2009, 2020 Biblica, Inc. “Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.
- **Biblica® Open Yoruba Contemporary Bible™**: © 2009, 2017 Biblica, Inc. “Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.

[LEB](https://lexhampress.com/LEB-License): Scripture quotations marked (LEB) are from the
[Lexham English Bible](https://lexhampress.com/LEB-License). Copyright 2012 [Logos Bible Software](https://www.logos.com). Lexham is a
registered trademark of Logos Bible Software. It may be given away, but not sold on its own.

"World English Bible" is a trademark of eBible.org. The name may be used for unchanged copies only.

## Adding a version

1. Put the file in `bibles/`.
2. Describe it in `versions.json`.

Only add a version that is in the public domain, or whose owner allows everyone to share it. That a text can be found
online does not mean that.
