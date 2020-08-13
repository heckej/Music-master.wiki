# Detecting vs. recognising
There's another page on this wiki on recognising song data (artist, title etc.). We'll use the term _detecting_ when it's about _finding the string that represents some information_ about the song in some user input, e.g. the name of the artist, the title etc. When we want use that information to find a song in the database, we need to link those data to the database, and therefore we need to _recognise_ the artist, title etc.

# Detecting intents
Before even detecting song data, we need to know whether any song data could be available. Therefore, we need to know the user's _intent_. If the detected intent needs some extra information, we could check whether that information is already given, by trying to detect the artist, title etc. Using **Microsoft LUIS** we can easily distinguish separate intents and retrieve extra detected entities, e.g. the song title.
