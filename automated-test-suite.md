


| Test Word   | Code      |  Name |  Explanation  |
|:----------|:-------------|:------|:----------|
|  | fsc  | final sonorant consonant |  |
| col 2 is |    centered   |   $12 |  |
| col 3 is | right-aligned |    $1 |  |

/* static table of rules */
voyc.ru = [
        // endings
        {code:'fsc', name:'final sonorant consonant: live'},
        {code:'fnsc', name:'final non-sonorant consonant: dead'},
        {code:'ovs', name:'Open vowel short: dead'},
        {code:'ovl', name:'Open vowel long: live'},

        // tones
        {code:'mcl', name:'Mid-class live: M'},
        {code:'mcd', name:'Mid-class dead: L'},
        {code:'mc1', name:'Mid-class mai eak: L'},
        {code:'mc2', name:'Mid-class mai toh: F'},
        {code:'mc3', name:'Mid-class mai dtree: H'},
        {code:'mc4', name:'Mid-class mai chatawa: R'},
        {code:'hcl', name:'High-class live: R'},
        {code:'hcd', name:'High-class dead: L'},
        {code:'hc1', name:'High-class mai eak: L'},
        {code:'hc2', name:'High-class mai toh: F'},
        {code:'lcl', name:'Low-class live: M'},
        {code:'lcds', name:'Low-class dead short: H'},
        {code:'lcdl', name:'Low-class dead long: F'},
        {code:'lc1', name:'Low-class mai eak: F'},
        {code:'lc2', name:'Low-class mai toh: H'},
        {code:'exp', name:'Exception to the rules.'},

        // silent tone mark on ending consonant

        // consonant clusters
        {code:'cct', name:'True consonant cluster', details:'English-speakers call this a dipthong.  Combine multiple consonants into a single sound. { ก, ข, ค, ต, ป, ผ, พ } + { ร, ล, ว } '},
        {code:'ccf', name:'False consonant cluster', details:'One of five consonants (จ, ซ, ท, ส, ศ) followed by a silent ร.'},
        {code:'cclh', name:'consonant cluster with leading ห', details:'The ห is not pronounced, but is used to raise the class of the next consonant in the cluster to high class.  Similar to how a tone mark is used.'},
        {code:'cclha', name:'consonant cluster with leading อ', details:'The อ is not pronounced, but is used to raise the class of the next consonant in the cluster to high class.  This applies to only four words:  .'},
        {code:'ccredup', name:'Reduplication', details:'A single consonant is used twice, as the end of the previous syllable, and the beginning of the next.'},
        {code:'ccivo', name:'Inherent vowel, short o', details:'A short o sound invoked between initial and final consonant.'},
        {code:'cciva', name:'Inherent vowel, short a', details:'A short a sound invoked with one standalone consonant.'},
        {code:'ccive', name:'Inherent vowel, short a, enepenthetic', details:'A short a sound inserted between two incompatible consonants, creating an extra syllable instead of a dipthong.'},
];

                                                          528,0-1       Bot
