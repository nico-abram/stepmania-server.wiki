The request_start_game controller handles the NSCRSG packet when it's recieved. The client sends this packet to request game start, select a song and tell the server if they have a song. This packet contains 5 things: 


-A usage int which identifies the use of the packet(start song/select song, tell the server if they have a song)

-The song title

-The song subtitle

-The song artist

-The song's filehash(Only in client protocol version 4)

First the controller calls models.Song.find_or_create to get the object which represents the row in the songs table which matches the information from the package, which adds it to the table if it doesnt already exist. With it, it checks the usage int to call one of it's own functions start_game_request and check_song_presence.


start_game_request checks if the user already selected the song they sent, and selects it if they didn't(Send chat message and send NSCRSG packets to all the users in the room so they answer with weather or not they have the song). If they did, it calls request_launch_song.

check_song_presence simply checks the value of usage(0 means they dont have the song and 1 means they do).

request_launch_song checks if any users are ingame, in options or in the evaluation screen. If it finds any it sends chat messages and returns. If it doesn't, it creates a new models.Game row in the gamess table, sends a chat message, updates the room status and sends NSCRSG requesting song start.

