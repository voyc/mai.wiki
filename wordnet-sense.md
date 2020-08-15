https://wordnet.princeton.edu/documentation/senseidx5wn

## Sense Key Encoding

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