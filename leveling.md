# Leveling

The goal of leveling is to recommend appropriate stories to a student depending on his vocabulary.  An appropriate story is one that has many known words and a few new words.  (Coach and student are expected to sometimes override these recommendations and instead choose stories based on the student's interest in the subject matter.)

The "level" of a word is an index from 1 to 100.<br/>
A lower level indicates a more common word.<br/>
A higher level is more advanced, rarely-used word.

The level of a story is the weighted average of the levels of all the words used in the story.

The levels of words and stories are re-calculated on the server once each day.

## Calculate level of all words in the dictionary

1. Make the mean-table in memory with an entry for every word/mean in the dictionary.  Each entry in the table contains word, mean, old-count, old-level, new-count, new-level.

2. Read all the stories.  For each:
* open the consolidated words field into an array
* (the number of loc items in the array is the use-count for that word/mean)
* add the use-count to the new-count in the master word table

3. Loop thru the mean table saving lowest and highest use-count.

4. Loop thru the mean table again.  For each entry:
* calculate and set the level for the mean, by interpolating an index from 1 to 100 as follows:
  * level = 100 - (use-count * (high-low)/high)
* Update mean table record setting count and level if changed.

## Calculate level of all stories

1. Read all stories.  For each:
* open the consolidated words field into an array
* get the level of each word from the dictionary
* save total-use-count
* save total-level as level*use-count

2. Calculate average-level.
* average-level = total-level / total-use-count
* update the story record, setting level
