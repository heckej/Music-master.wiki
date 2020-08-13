# Introduction
When analysing a user request, we'd like to understand which song or artist the user is talking about. We'll assume that some instance already decided with a high degree of certainty (that _some words_ (a string) are meant to be a `song title`, a `artist` etc. That's not all. We still need to know how that string can be linked to a database of songs. A string can be categorised according to the rule:
* The string is meant to be a something that is in the database (i.e. _known_).
* The string is *not* meant to be something that is in the database (i.e. _unknown_).

Therefore, _user input_ can be subject to one of two invariants:
* The user only inputs data that is either in the database (i.e. known song).
* The user input is either meant to be something that is in the database (i.e. known song), something that could possibly be in the database, but is not (i.e. unknown, existing song), or maybe even something that could not possibly be in the database (i.e. unknown, non-existing song).


# Deciding about _known_ and _unkown_ songs
Based on the invariants stated above, we'll consider two separate design cases.

## Every song is meant to be a known song.
According to the first invariant, user input should always be treated as something that is in the database, but not necessarily literally. To find the actual song, we'd have to find the song that is 'most alike' the 'song' we got based on the user input.

Assuming that a song can be uniquely identified by its title and artist (ignoring several cases in which artists did a remake of their songs etc.), we'll consider both to be equally important, unless one is more alike an existing instance of its type than the other.

**Example**
> We have a title and an artist name given.

> Let's say there is an artist in the database whose name resembles the given artist name very much.

> Let's say there is a song in the database whose title resembles the given title relatively well, but not as well as the match between the artist names did.

> *Conclusion*: we consider the closest artist name to be the 'true' artist name, and we start looking for a song by that artist. Now we match the title to the best resembling song title by the selected artist.

Depending on the _quality of the matches_ in the example above we could say we found our song (per definition, even if it is not the song that the user was looking for) or we could say that the search didn't yield any results.

## Songs can be unknown.
Now we'll expand the previous case by recognising actually existing songs that are not in the database. In this case we need some external song information database, say Last.fm. By looking up the song title or artist in an external database (or at least the approximating string which we got), we're able to recognise songs that are not in the database, and use this information to inform the user more comprehensively ('I don't know what you mean.' vs. 'I know that song, but it's not in my collection.'). 
In case the external database doesn't recognise the song either, we could consider it to be a non-existing song.

A few flow diagrams based on this idea are the following:
![afbeelding](https://user-images.githubusercontent.com/36644549/90156790-2d65e080-dd8d-11ea-8d48-b6f32877acdd.png)

![afbeelding](https://user-images.githubusercontent.com/36644549/90161397-58ebc980-dd93-11ea-8637-fea46b27a587.png)