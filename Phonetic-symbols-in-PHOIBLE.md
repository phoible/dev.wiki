In order to consistently represent all phonemes described in the doculects in PHOIBLE, several additions to the approved International Phonetic Alphabet (IPA) glyph set were needed. This page describes those additions. It also describes any idiosyncracies in our interpretation and usage of approved IPA glyphs. When we say "official IPA" we are referring to [the 2005 update of the full chart](https://www.internationalphoneticassociation.org/content/full-ipa-chart). 

Note: the isolated diacritics below are rendered with a preceding `U+00A0 NO-BREAK SPACE` so that they look nice and are easier to see. Beware of this if you try to copy-paste from this page.

# Glyphs not part of official IPA

## Fortis ` ͈`
TODO: describe use of `U+0348 COMBINING DOUBLE VERTICAL LINE BELOW`

## Non-sibilant fricatives ` ͇`
TODO: describe use of `U+0347 COMBINING EQUALS SIGN BELOW`

## Retroflex clicks `‼`
`U+203C DOUBLE EXCLAMATION MARK` is used to represent retroflex clicks, which are reported in [!Xun](http://phoible.org/languages/xuu).

## Frictionalized diacritic ` ͓`
The frictionalized diacritic `U+0353 COMBINING X BELOW` is used in PHOIBLE to represent these types of sounds:
- Click consonants where the release of the anterior closure involves an ingressive "sucking" sound similar to a fricative. In such cases the diacritic is placed on the click glyph, not on the glyph indicating the posterior closure location. Example: `kǃ͓ʰ`
- "Frictionalized" vowels.
- Sounds involving voiceless velar lateral frication: `ʟ̥͓`, `ɬʟ̥͓`, `kʟ̥͓ʼ`.

## Superscript glottal stop
TODO: describe issues surrounding (pre)glottalization and creaky voicing

# Atypical use of official IPA glyphs

## Diphthongs
TODO: describe using i/u instead of j/w, and the use of the non-syllabic marker. Discuss why (keeps feature vectors clean).

## Prenasalization place matching
TODO: discuss place matching for pre-nasals.

## Affricate place matching
TODO: describe our handling of coronal affricates.

## Modifier letters `ʷ`, `ˠ` and `ˤ`
- In PHOIBLE we do not use `U+0334 COMBINING TILDE OVERLAY`, which the IPA defines as "velarized or pharyngealized". For velarized articulations we use `U+02E0 MODIFIER LETTER SMALL GAMMA`, for pharyngealized we use `U+02E4 MODIFIER LETTER REVERSED GLOTTAL STOP`.
- In PHOIBLE we use `U+02B7 MODIFIER LETTER SMALL W` for labialized articulations and `U+02E0 MODIFIER LETTER SMALL GAMMA` for velarized articulations. If a source describes a sound as "labio-velarized" we use both modifier letters together.

# Ordering of diacritics and modifier letters
TODO: describe our canonical ordering rules.
