Obviously:
## Integration
* Playlist(s) within a note (which we currently have both with iframe and spotify API plugin) 
* Lyrics ? Is there a way to pull them instead of having to retype? 
(You can embed lyrics from the web player and THEY use Musixmatch, so I would think it's just a chain of APIs but.) 
* Print what song was playing when you wrote x thing
* Currently playing (sync from web player or desktop) (not a print command as much as just ...showing up, though being able to do both is great) 
    * Does the embed allow you to fully integrate the web player? eg, can you just play Spotify fully within a program like Obsidian? 
    * Theoretically, you CAN dump almost all your library into one playlist (I have one like that) so...it's not entirely necessary 
        * BUT it makes everything really slow because it's Spotifiception
        * ALSO that doesn't let you browse/let Spotify choose/you can't play with subfolders from embeds 
which brings us to: 

## Recommendations 
* Is it possible to create a new playlist based on: 
    * Prior played songs in a given embed? 
    * Words or concepts (can Spotify pull from site title/content or note where it's embedded?? probably not, data sharing stuff) 
    * Search terms?
    * all playlists within a folder?  
    * Multiple embeds on the same page?
        * Eg: this page has 3 playlists embedded, these are the things they have in common, based on that we recommend...
    * The same kind of playlists they already create (eg "you listen to this in the afternoon on Thursdays") but taking into consideration program open???

## Thoughts:  
A lot of these sound **SUPER** not possible but it'd be cool if they were... 

**Alternate idea:** is there a way to not necessarily use Spotify's API directly for all this but use, say, a python or JS script -> Spotify API (create playlist) -> embed code? 
* For example: if you can print what song you were playing and can pull a dataview list of songs you have played at certain times, then use recommendation engine to create 10-20 more songs based on those, create a playlist and embed.
* Another example: It brings up an input window, you type in a concept like "dark academia", it pulls up songs frequently on playlists titled that. (There's probably something out there that does that already). -> API to put those on a playlist -> Embed   