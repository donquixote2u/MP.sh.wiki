## DESCRIPTION

Music Player - (bourne) shell script cgi html frontend for mpc/mpd cli music player combo

This is a shell script (bourne shell, or .sh type ) designed to be run by a webserver as a cgi;  A sample config for the Lighttpd web server to allow shell script cgi is included.

The script generates a simple html form that when returned to the server passes commands to the MPC Command Line Interface, which in turn operates the MPD music player.

![sample ](https://github.com/donquixote2u/MP.sh/blob/master/MP_Screenshot.jpg)

## OPERATION

The interface closely follows the mpc command line interface operating pattern:

1) enter the search criteria for your desired music - choose the field type from the drop-down (Artist/Genre/Type, Song) and the search words - part words are ok, case-insensitive, (so "WE" would find "We", "Week" etc) and press "Search"

2) a list of all eligible songs will be returned; you can repeat step 1) to further refine the search

3) when ready, press "add to playlist" and it will do so; You may go back to step 1) to search for more tracks, and keep adding to the playlist, or go to step 4)

4) When ready to play the playlist, just use the Play buttons to start/pause/skip/etc ; you will see the MPD status change.


