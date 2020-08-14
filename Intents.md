# Intents
The intents that should be distinguished by the LUIS model are the following:
* **NextSong**:
   play the next song.
* **None**
* **PlayByArtist**:
   play a song by the detected artist.
* **PlayByGenre**:
   play a song of the detected genre.
* **PlayByTitle**:
   play the song given by the detected title.
* **PlayByTitleArtist**:
   play the song given by the detected title and the detected artist.
* **PlayRandom**:
   play some music (can be based on an algorithm that knows about preferences)
* **PreviousSong**:
   play the previous song.
* **StartPlaying**:
   resume playing if stopped/paused.
* **StopPlaying**:
   pause the current song.
* **VolumeDown**:
   lower the volume, pause the song if volume becomes zero.
* **VolumeUp**:
   increase the volume.

## PlayByGenre
```
if genre detected
   if known genre (i.e. literally in database or big resemblance with a genre from the database)
      select a song title, artist with that genre (can be based on preferences)
   else if unknown genre
      ask the user for a synonym of the genre
      save the synonym if synonym is known genre
         else ask again for synonym or allow to cancel
else if no genre detected
   ask for genre + go to 'genre detected'
```

## PlayByTitle
```
if title detected
   if known title
      if unique title (rather unique: much better resemblance with one title than with the others)
         play the selected song
      else if ambiguous title (several 'good' possibilities, no result that is much better than the others)
         propose to user: possible songs, artists
         let the user choose
         play the chosen song
   else if unknown title
      propose the closest title (which should have a 'bad' resemblance score)
```