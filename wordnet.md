Princeton, no longer updated

The full wordnet database has been downloaded to Judson ~/Downloads
wn3.1.dict.tar.gz  16MB
wn3.1.dict/dict/dbfiles/ 17MB

Documentation
https://wordnet.princeton.edu/documentation

A topic map implementation
https://www.visual-thesaurus.com/wordnet.php

concordance - alphabetical list of principal words of a book
index - alphabetical list of topics
lemma - word that stands at the head of a definition in a dictionary.  In english, the lemma is the singular masculine infinitive
lexeme - a unit of meaning, the lemma and its forms.  run, runs, running all one lexeme, the lemma is run.
stem - the part that never changes.  produce, producer, producing, production; the stem is produc
corpus
lexicon

example:
lemma: produce
lexeme: produce, producer, producing, production
stem: produc

synset - A synonym set; a set of words that are interchangeable.
hypernym - superordinate
hyponym - subordinate
unique beginner - a sunset with no hypernym
word - word
collocation - word combination, eg. "fountain pen", "take in"

pos - part of speech: noun, verb, adj, adv 

Adjectives may be organized into clusters containing head synsets and satellite synsets. 

Adverbs generally point to the adjectives from which they are derived.

[[wordnet pointers]]

[[wordnet sense]]

## notes

cntlist
verb.Framestext

nouns have tops
adjectives have heads and satellites
verbs have frames


lexicon - dictionary
lexicography - the practice of making dictionary files

lexis - gr. word or speech
lexical - relating to words or vocabulary

lexicography files
{} - each row is wrapped with braces and terminated with a newline
[] - each synset is wrapped in square brackets
() - each definition is wrapped in parens

definition = meaning = sense

simplest structure
{ entity, (that which is perceived...distinct existence) }
two fields, word and definition, separated by a space
the word has a trailing comma because it could potentially be part of a list
the definition is wrapped in parens ()

first complication
{ physical_entity, entity,@ (an entity that has physical existence) }
two words in a list
word comma symbol
symbols: 
no symbol, comma only
@ - hypernym
+ - derivationally related form
! - antonym
#m - member holonym

digit appended to word
{ nutrient1, substance1,@ (any substance (such as a chemical element or inorganic compound) that can be taken in by a green plant and used in organic synthesis) }

brackets
list of words and bracketed sets, commas after words but not after bracketed set
{ [ animal, verb.creation:animalize,+ verb.creation:animalise,+ ] animate_being, [ beast, adj.all:inhumane^beastly,+ adj.all:inhumane^bestial,+ ] brute, [ creature, verb.creation:create,+ ] fauna, organism,@ noun.animal:kingdom_Animalia,#m (a living organism characterized by voluntary movement) }

filename colon word comma symbol
verb.creation:animalize,+

^ caret followed by another word
{ food, [ nutrient, adj.all:wholesome^nutrient,+ verb.consumption:nutrify,+ ] substance1,@ (any substance that can be metabolized by an animal to give energy and build tissue) }

{ [ substance, adj.all:substantial,+ ] matter,@  noun.relation:part,@ (the real physical matter of which a person or thing consists; "DNA is the substance of our genes") }
{ substance1, matter,@ (a particular kind or species of matter with uniform properties; "shigella is one of the most toxic substances known to man") }







