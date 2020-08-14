Princeton, no longer updated

The full wordnet database has been downloaded to Judson ~/Downloads
wn3.1.dict.tar.gz  16MB
wn3.1.dict/dict/dbfiles/ 17MB

Documentation
https://wordnet.princeton.edu/documentation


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


sense_key  = lemma%lex_sense

where lex_sense = ss_type:lex_filenum:lex_id:head_word:head_id

or

sense_key  = lemma%ss_type:lex_filenum:lex_id:head_word:head_id

ss_type (synset_type):
  1  NOUN 
  2  VERB 
  3  ADJECTIVE 
  4  ADVERB 
  5  ADJECTIVE SATELLITE

lex_filenum: two-digit number corresponding to a filename


