# Maargam Bible versions (downloads)

Optional Bible versions for the Maargam app (Settings > More Bible versions). Each file is a
read-only SQLite database holding one New Testament, **unedited**, built from the eBible.org
archive named below by `npm run build:packs` in the Maargam source repository. The app
downloads a file from `packs-1/` and uses it only if its size and SHA-256 equal the catalog
compiled into the app (`SHA256SUMS` here lists the same hashes).

| File | Version | Language | Licence | Source |
|---|---|---|---|---|
| `packs-1/eng-bsb-1.sqlite` | Berean Standard Bible (BSB) | English | Public domain | eBible.org `engbsb` |
| `packs-1/eng-kjv-1.sqlite` | King James Version (1769) | English | Public domain (outside the UK; Crown letters patent apply to printing in the UK) | eBible.org `eng-kjv` |
| `packs-1/eng-asv-1.sqlite` | American Standard Version (1901) | English | Public domain | eBible.org `eng-asv` |
| `packs-1/tel-otcv-1.sqlite` | Biblica® Open Telugu Contemporary Version™ (OTCV) | Telugu | CC BY-SA 4.0 | eBible.org `telotsa` |

## `packs-2/` — the Old Testament halves

The same four versions, each as its own **Old Testament** file (`<id>-ot-1.sqlite`), built by
the same `npm run build:packs` from the same archives and published the same way. The app uses
one only if its size and SHA-256 equal the catalog compiled into it; the downloaded OT version
is what lets the book picker open Genesis onwards.

| File | Version | Language | Licence | Source |
|---|---|---|---|---|
| `packs-2/eng-bsb-ot-1.sqlite` | Berean Standard Bible (BSB), Old Testament | English | Public domain | eBible.org `engbsb` |
| `packs-2/eng-kjv-ot-1.sqlite` | King James Version (1769), Old Testament | English | Public domain (outside the UK) | eBible.org `eng-kjv` |
| `packs-2/eng-asv-ot-1.sqlite` | American Standard Version (1901), Old Testament | English | Public domain | eBible.org `eng-asv` |
| `packs-2/tel-otcv-ot-1.sqlite` | Biblica® Open Telugu Contemporary Version™ (OTCV), Old Testament | Telugu | CC BY-SA 4.0 | eBible.org `telotsa` |

**OTCV attribution (CC BY-SA 4.0):** Biblica® Open Telugu Contemporary Version™, Copyright
© 1976, 1990, 2022, 2024 by Biblica, Inc. Licensed under the Creative Commons
Attribution-ShareAlike 4.0 International License
(https://creativecommons.org/licenses/by-sa/4.0/). Text unmodified (verse text extracted
from USFM; notes and headings omitted). "Biblica" is a trademark of Biblica, Inc. The
original is available free at biblica.com and open.bible.

Each version's own copyright page, as shipped in its archive, is in `licenses/`.

## `packs-3/` — Telugu Bible, Old Version (BSI)

| File | Version | Language | Licence |
|---|---|---|---|
| `packs-3/tel-bsi-1.sqlite` | Telugu Bible, Old Version, New Testament | Telugu | © The Bible Society of India. Used by permission |
| `packs-3/tel-bsi-ot-1.sqlite` | Telugu Bible, Old Version, Old Testament | Telugu | © The Bible Society of India. Used by permission |

Built from the owner's digital copy (`cybercam/bibles_json`, `bible_telugu.json`). 140 stray
typing marks were removed (five stood between two words and became a space); the words are unchanged. The copy lacks Exodus 7:25. This text is
**not** openly licensed: the permission is for the Maargam app, so ask the Bible Society of
India before using it anywhere else.

## `packs-5/` — Telugu Bible, Old Version (BSI), corrected

| File | Version | Language | Licence |
|---|---|---|---|
| `packs-5/tel-bsi-r3-1.sqlite` | Telugu Bible, Old Version, New Testament | Telugu | © The Bible Society of India. Used by permission |
| `packs-5/tel-bsi-ot-r3-1.sqlite` | Telugu Bible, Old Version, Old Testament | Telugu | © The Bible Society of India. Used by permission |

The `packs-3/` text with faults of the digital copy put right: 4,449 spaces that cut a word in
two were removed, a misprinted letter was corrected in 172 places, and three names were
respelled in 9 verses of Numbers. Nothing else differs. A stand-in until the Bible Society of
India sends a clean file. The same permission and limits apply. `packs-3/` stays for apps that
already point to it.

Apart from `packs-3/` and `packs-5/`, only versions whose licence allows free redistribution are published
here. Other copyrighted versions (for example the NKJV) are not, unless their rights holders
grant permission.

Files are never replaced: a new edition gets a new folder (`packs-2/`), so a hash in an
installed app always refers to the same bytes.
