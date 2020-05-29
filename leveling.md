# Leveling

The goal of leveling is to recommend appropriate stories to a student depending on his vocabulary.  An appropriate story is one that has many known words and a few new words.

Coach and student are expected to override these recommendations when desired to choose stories based on the student's interest in the subject matter.

The level is an index from 0 to 100.<br/>
A lower level indicates a more common word.<br/>
A higher level is more advanced, rarely-used word.

For a story, the level is the average of the levels of all the words in the story, weighted by use-count.

## Calculate level of all words in the dictionary

server-side analysis executed once per day

make a table with an entry for every word/meaning in the dictionary
* word
* mean
* old count
* old level
* new count
* new level

read all the stories.  for each:
* open the consolidated words field into an array
* the number of loc items in the array is the use count for that word
* add the use count to the new count in the master word table

loop thru the mean table calculating lowest and highest use count

loop thru the mean table.  for each entry:
* calculate and set the level for the mean, by interpolating an index from 1 to 100.
  * level = 100 where use-count = lowest-count (lowest-count will probably be zero)
  * level = 1 where use-count = highest-count
  * level = use-count - low-count * highest-count - lowest-count
  * level = 100 - (use-count * (high-low)/high)

* update mean table record if new count or level is different from the old


make a table counting words/meanings
        find highest use count, and lowest use count
        interpolate an index from 0 to 100 for each use count
        store count and level for all words in dict
