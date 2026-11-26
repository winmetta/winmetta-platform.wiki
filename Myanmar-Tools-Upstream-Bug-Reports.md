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

Record of two bugs found in Google's [myanmar-tools](https://github.com/google/myanmar-tools) 1.1.3 while building the [`@winmetta/myanmar-convert`](https://github.com/winmetta/winmetta-platform/tree/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert) package, and of whether they have been reported. **Both were reported on 2026-11-26:** [#124](https://github.com/google/myanmar-tools/issues/124) and [#125](https://github.com/google/myanmar-tools/issues/125). The sections below are the write-up behind the reports. The package works around both in its own code and does not patch the library ([design doc §5.4](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/docs/myanmar-converter.md)).

## Table of contents

- [Reporting status](#reporting-status)
- [Bug 1: vowel sign E after a stacked consonant](#bug-1-vowel-sign-e-after-a-stacked-consonant)
- [How the package works around bug 1](#how-the-package-works-around-bug-1)
- [Bug 2: a lone digit four becomes an abbreviation sign](#bug-2-a-lone-digit-four-becomes-an-abbreviation-sign)
- [Tested on upstream main](#tested-on-upstream-main)
- [Before filing](#before-filing)

## Reporting status

| Bug                            | Direction        | Reported        | Upstream issue                                                                 | Workaround in the package                                                                                                                                             |
| ------------------------------ | ---------------- | --------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. ေ after a stacked consonant | Unicode → Zawgyi | yes, 2026-11-26 | [google/myanmar-tools#124](https://github.com/google/myanmar-tools/issues/124) | [`unicodeToZawgyiStackedE`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.ts) |
| 2. lone ၄ becomes ၎            | Zawgyi → Unicode | yes, 2026-11-26 | [google/myanmar-tools#125](https://github.com/google/myanmar-tools/issues/125) | [`protectLoneFour`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.ts)         |

Searched the upstream issue list on 2026-11-26 for "stacked", "kinzi", "104E", "၎" and "ဒ္ဒေ" and found no existing report. Related closed issues about wrong conversions: #21, #26, #30.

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

## How the package works around bug 1

Zawgyi stores a syllable in the order you see it, so ေ comes first. Unicode stores it in spoken order: consonant, stacked consonant, medials, then ေ. For `ဒ္ဒေ`:

| Encoding       | Order of the code points                                |
| -------------- | ------------------------------------------------------- |
| Unicode        | ဒ (U+1012), virama (U+1039), ဒ (U+1012), ေ (U+1031)     |
| Correct Zawgyi | ေ (U+1031), ဒ (U+1012), ၵ (U+1075, the stacked ဒ glyph) |

For ordinary syllables the library moves ေ to the front correctly. For a syllable with a stacked consonant it leaves ေ after the stacked glyph (ဒ, U+1075, ေ). In `နိဒ္ဒေသ` that puts ေ between the stacked glyph and သ, so reading the Zawgyi back attaches ေ to သ and gives `နိဒ္ဒသေ`.

**Why the text is split first.** Moving every ေ that follows a stacked glyph to the front breaks `ဓမ္မစေ`: the stacked glyph is in ဓမ္မ, but the ေ belongs to the next letter စ, and the library already puts it before စ correctly. The fix has to know which syllable owns the ေ.

**What [`unicodeToZawgyiStackedE`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.ts) does:**

1. A pattern finds only syllables written as base consonant, virama, consonant, any medials (ျ ြ ွ ှ), then ေ, then any trailing vowels and marks. In `ဓမ္မစေ` the ေ comes after စ, not after the stack, so that text is not matched.
2. The text is split into matched syllables and everything else, and each piece goes through the library separately.
3. In each matched piece, a second pattern looks for the Zawgyi base glyph, the stacked glyph or glyphs, then ေ, and moves the ေ in front of the base. The base can be a short form, as in `န္တေ`, where န uses U+108F.
4. Unmatched pieces stay exactly as the library produced them, so everything else behaves as before.

### Checks and limits

- [`zawgyi-fixes.test.ts`](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/packages/myanmar-convert/src/zawgyi-fixes.test.ts) checks that the library bug still exists (so a library fix will make it fail and tell us to remove the workaround), that five words round-trip (`နိဒ္ဒေသ`, `အစိန္တေယျ`, `ဗုဒ္ဓဃောသ`, `ပါတိမောက္ခမေဒိနီ`, `ဓမ္မစေတီ`), and that `ဓမ္မစေ` is unchanged.
- In the library-title round trip (2026-11-25), 1,854 of 1,862 titles came back unchanged through Zawgyi.
- The fix covers only the shape above; a rare syllable shape could still come out wrong.
- Converting the matched syllables on their own assumes the library's output for a syllable does not depend on its neighbours. That held in all tests but is not proved in general.
- A Burmese reader should check the Pāḷi items of the [review sheet](https://github.com/winmetta/winmetta-platform/blob/88ce91591675af35f4481ad0fa2490eca5a61729/docs/myanmar-converter-review.md) in the Zawgyi-One font before go-live.

## Bug 2: a lone digit four becomes an abbreviation sign

**Title:** Zawgyi → Unicode: the digit ၄ (U+1044) is converted to ၎ (U+104E) when it is not part of ၎င်း

```js
const tools = require("myanmar-tools");
const c = new tools.ZawgyiConverter();

c.zawgyiToUnicode("အပိုင္း ၄"); // 'အပိုင်း ၎'   (U+1044 became U+104E)
c.zawgyiToUnicode("၄ ခု"); // '၎ ခု'
c.zawgyiToUnicode("က၄"); // 'က၎'

c.zawgyiToUnicode("၄"); // '၄'  (alone: fine)
c.zawgyiToUnicode("အပိုင္း ၄ ခု"); // 'အပိုင်း ၄ ခု'  (fine here)
```

Expected: the digit stays ၄ (U+1044) in all of these. Whether it changes depends on what surrounds it, so the same digit is kept in one sentence and changed in another. Zawgyi typists write ၎င်း as ၄င်း, so converting U+1044 to U+104E makes sense when it is followed by င်း, but not for a number on its own, such as a chapter number or a count. The package keeps ၄ unless the next character is a digit or င.

## Tested on upstream main

On 2026-11-26 both bugs were reproduced on upstream `main` (commit `13e4af6`, 2024-03-26, the latest commit; it is the 1.2.0 source, which npm publishes unbuilt). The project's own build needs old dev dependencies (including a PhantomJS download), so the converter was built without it: the three rule files in `clients/js/resources/` were substituted into `src/zawgyi_converter.ts` the way `gulpfile.js` does, then compiled with a current TypeScript compiler. This tested the converter only, not the detector.

Every input below gave identical output on that build and on npm 1.1.3:

- **Bug 1:** `နိဒ္ဒေသ`, `ဒ္ဒေ`, `ပက္ခေ` and `စက္ကေ` still get ေ after the stacked glyph, and `နိဒ္ဒေသ` does not round-trip.
- **Bug 2:** `အပိုင္း ၄`, `၄ ခု` and `က၄` still convert ၄ to ၎, while `၄` alone and `အပိုင္း ၄ ခု` keep it.

So the issues can say they reproduce on `main` as well as on 1.1.3. Not tested: the C++, Java, PHP and other clients, which share the rules but were not run.

## Before filing

- Done on 2026-11-26: upstream `main` was tested, see [Tested on upstream main](#tested-on-upstream-main). Both bugs are still there. The fix may belong in the CLDR transform rules that myanmar-tools copies (`genconvert/`); say so in the issue if you confirm the rule is shared.
- The issues are filed from the GitHub account of whoever files them. Keep them generic: no mention of Win Metta books, teachers or internal systems.
- File each bug as its own issue.
