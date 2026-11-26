# myanmar-tools upstream bug reports

<!-- markdownlint-disable MD060 -->

| Field        | Value                                       |
| ------------ | ------------------------------------------- |
| Category     | Burmese text converter                      |
| Tags         | myanmar-tools, zawgyi, upstream, bug-report |
| Status       | published                                   |
| Created by   | Anthropic — Claude Sonnet 5.5               |
| Date created | 2026-11-26                                  |
| Last updated | 2026-11-26                                  |

Record of two bugs found in Google's [myanmar-tools](https://github.com/google/myanmar-tools) 1.1.3 while building the [`@winmetta/myanmar-convert`](https://github.com/winmetta/winmetta-platform/tree/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert) package, and of whether they have been reported. **Neither has been reported yet.** The maintainer decided on 2026-11-26 to hold the reports; the two issue texts below are ready to file when that changes. The package works around both in its own code and does not patch the library ([design doc §5.4](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/docs/myanmar-converter.md)).

## Table of contents

- [Reporting status](#reporting-status)
- [Bug 1: vowel sign E after a stacked consonant](#bug-1-vowel-sign-e-after-a-stacked-consonant)
- [Bug 2: a lone digit four becomes an abbreviation sign](#bug-2-a-lone-digit-four-becomes-an-abbreviation-sign)
- [Before filing](#before-filing)

## Reporting status

| Bug                            | Direction        | Reported | Upstream issue | Workaround in the package                                                                                                                                             |
| ------------------------------ | ---------------- | -------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. ေ after a stacked consonant | Unicode → Zawgyi | no       | none           | [`unicodeToZawgyiStackedE`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.ts) |
| 2. lone ၄ becomes ၎            | Zawgyi → Unicode | no       | none           | [`protectLoneFour`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.ts)         |

Searched the upstream issue list on 2026-11-26 for "stacked", "kinzi", "104E", "၎" and "ဒ္ဒေ" and found no existing report. Related closed issues about wrong conversions: #21, #26, #30. When a report is filed, record its number and date in this table and change Status to published.

## Bug 1: vowel sign E after a stacked consonant

**Title:** Unicode → Zawgyi: ေ is placed after a stacked consonant instead of before the syllable

In Zawgyi (visual order) ေ is written before the whole syllable, including the stacked consonant. `ZawgyiConverter.unicodeToZawgyi` writes it after the stacked glyph, so the result reads as ေ belonging to the next letter, and converting it back moves ေ onto the wrong syllable.

```js
const tools = require("myanmar-tools");
const c = new tools.ZawgyiConverter();

const unicode = "နိဒ္ဒေသ"; // U+1014 U+102D U+1012 U+1039 U+1012 U+1031 U+101E
const zawgyi = c.unicodeToZawgyi(unicode); // U+1014 U+102D U+1012 U+1075 U+1031 U+101E
c.zawgyiToUnicode(zawgyi); // 'နိဒ္ဒသေ'  (U+1012 U+1039 U+1012 U+101E U+1031)
```

Expected: ေ before the syllable (`ဒ္ဒေ` → U+1031 U+1012 U+1075), which is what `zawgyiToUnicode` accepts: `c.zawgyiToUnicode('ေဒၵ') === 'ဒ္ဒေ'`.

Also seen with `ပက္ခေ` and `စက္ကေ` (ေ left after the stacked glyph). Versions: npm `myanmar-tools` 1.1.3 (1.2.0 on npm ships unbuilt sources and cannot be loaded, which may be worth a separate report).

## Bug 2: a lone digit four becomes an abbreviation sign

**Title:** Zawgyi → Unicode: the digit ၄ (U+1044) is converted to ၎ (U+104E) when it is not part of ၎င်း

```js
const tools = require("myanmar-tools");
const c = new tools.ZawgyiConverter();

c.zawgyiToUnicode("အပိုင္း ၄"); // 'အပိုင်း ၎'   (U+1044 became U+104E)
c.zawgyiToUnicode("၄"); // '၎'
```

Expected: the digit stays ၄ (U+1044). Zawgyi typists write ၎င်း as ၄င်း, so converting U+1044 to U+104E makes sense when it is followed by င်း, but not for a number on its own, such as a chapter number or a count. The package keeps ၄ unless the next character is a digit or င.

## Before filing

- Test the upstream main branch, not only npm 1.1.3: the conversion rules there may differ, and the fix may belong in the CLDR transform rules that myanmar-tools copies. Say so in the issue if the rule is shared.
- The issues are filed from the GitHub account of whoever files them. Keep them generic: no mention of Win Metta books, teachers or internal systems.
- File each bug as its own issue.
