# Introduction
Given some user input, we want to find the related song in the database. However, the user may not give the exact information as it is in the database, so we need some way to find a match in the database that resembles the given song data well enough.

# Finding a match
## Levenshtein distance
An easy way to compare two strings is by counting how many additions, removals and/or replacements/edits are needed to get from one string to the other. The sum of the number of needed operations is called the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance). To start, we'll use this metric to compare a title provided by the user to all of the titles in the database, and in an analogous way for a given artist etc.

We could state that a **low Levenshtein distance means a close match**. However, where do we draw the line? Furthermore, long names tend to contain more mistakes (compared to the name in the database), so the Levenshtein distance may be big, while a very short name might resemble its 'match' much less, but with a better (i.e. smaller) Levensthein distance, simply because it's so short.
So, how should we compare the results of two separate Levenshtein measurements? Well, introducing the Levenshtein similarity ratio as
```
(|a|+|b|−lev(a,b))/(|a|+|b|)
```
we get a percentage of the similarity of two strings. By comparing the results of this formula, when applied to two separate pairs of strings, we have some idea of how to compare Levenshtein distances. However, it seems that this ratio is not useful when one of the strings is the empty string ...