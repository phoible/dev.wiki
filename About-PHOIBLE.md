The PHOIBLE wiki serves as a home for documentation of various design choices that had to be made when creating the database. It is under construction and evolving, and is not guaranteed to be a complete description of everything we did.

## Types of information available in PHOIBLE
Ideally, every phonological inventory in PHOIBLE would:

1. be published and citeable
2. describe all consonants, vowels, and tonemes
3. include information about major allophonic alternations

However, because PHOIBLE subsumes information from several pre-existing compilations of phonological inventories, not all inventories fully comply with the second and third criteria. Violations of the second criterion are limited to inventories that describe consonants and vowels but not tones; violations of the third criterion are discussed more fully below. Here is a table summarizing the information available in the various data sources subsumed by PHOIBLE.

Source | Tone | Allophones |
:------|:----:|:----------:|
UPSID  |  no  |     no     |
SPA    |  no  |     yes    |
SAPHON |  no  |     no     |
RA     |  no  |     no     |
GM     |  yes |     yes    |
PH     |  yes |     yes    |

What this means is that, if you're interested in a typological analysis of vowel qualities, or only care about comparing consonant place of articulation cross-linguistically, you should feel confident in using all the data in PHOIBLE. If instead you care most about the ratio of lexical tone languages to non-tonal languages, you should first restrict yourself to only the sources with a `yes` in the Tone column.

If you're interested in analyzing allophones, a further issue is that there is no standard for what counts as a “major” allophonic alternation, and levels of allophonic detail will necessarily vary from author to author. In all cases, if a phonological description includes *some* information about allophonic alternations, it is assumed that phonemes with no allophones mentioned do not exhibit “major” allophonic variation (in the judgment of the author(s)). For such phonemes, the sole allophone is treated as identical with the phonemic representation.

In phonological descriptions where *no* information about allophonic alternations was given about *any* of the phonemes, the description is considered incomplete with regard to allophonic information, and all phonemes of that inventory are given the value of `NA` for their allophones.
