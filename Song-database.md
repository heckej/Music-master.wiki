# Why a database?
It seems unavoidable to have a database containing at least _some_ information on the songs that are going to be played.

# Tables, entities etc.
## Identifiers
Let's assume that a song can be uniquely identified by its `title` and `artist` (though this assumption is not valid for many songs, it is simple enough).

## Table designs
### Song
**Key**: song_title + song_artist (unique pair)
```
+------------+-------------+------------+------------------+
| song_title | song_artist | album_title| path_to_song_file|
+------------+-------------+------------+------------------+
```

### Genre
**Key**: song_title + song_artist (unique pair)
```
+------------+-------------+-------+
| song_title | song_artist | genre |
+------------+-------------+-------+
```