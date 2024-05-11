# Additional columns

Additional columns will be added to both the game and playthrough tables.

Games will get the option to set a rating, expected playtime, and at least one additional custom (text) field. The existing platform field will be changed to allow multiple selections for games owned on multiple platforms.

Playthroughs will get a playthrough status, platform, version, time played, and also at least one additional custom (text) field.

It will be possible to toggle ll these extra fields (excelt playthrough status, that'll probably be part of the new data structure) on/off in the settings.

Playthrough status can be left empty, but will show below the game stats in the playthrough list if not empty. It will likely be a text field - I was thinking about giving pre-defines dropdown choices similar to the game status, but ultimately, I don't think this limitation is justified. I do expect things like "discarded" and "completed" to be recorded there, in case a game is played twice, first discarded and then completed. But I also expect things like "NG+1", "NG+2", etc. to be recorded there, for games with multiple playthroughs. Defining a dropdown list seems to restrictive, free text seems more appropriate. This also means that there won't be any color coding for the playthough status, if set it will just be regular text below the (potentially color coded) game status in the played list.
