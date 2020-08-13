# Intents
The intents that can be distinguished by the LUIS model are the following:
* NextSong
   - Play the next song.
* None
* PlayByArtist
   Play a song by the detected artist.
* PlayByGenre
   Play a song of the detected genre.
* PlayByTitle
   Play the song given by the detected title.
* PLayByTitleArtist
   Play the song given by the detected title and the detected artist.
* PlayRandom
   Play some music (can be based on an algorithm that knows about preferred music).
* PreviousSong
   Play the previous song.
* StartPlaying
   Resume playing if stopped/paused.
* StopPlaying
   Pause the current song.
* VolumeDown
   Lower the volume, pause the song if volume becomes zero.
* VolumeUp
   Increase the volume.