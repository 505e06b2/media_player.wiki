### Format
Playlists for this program are in M38U format, this means that the first line needs to be `#EXTM3U`  
To name a playlist, put `#PLAYLIST:[name]` underneath this line  
The rest of the file should be URLs to songs that are on-site, like `https://ダフティ.ssh.surf/music/Daft%20Punk/Discovery/03%20Digital%20Love.opus`  
Comments are allowed and start with `#` - as long as they aren't the 2 previously mentioned tags, they will be ignored

### Example
```
#EXTM3U
#PLAYLIST:Test
 
https://ダフティ.ssh.surf/music/Joji/Chloe%20Burbank%20Vol.%201/04%20Foie%20_bump_.opus
https://ダフティ.ssh.surf/music/Joji/Chloe%20Burbank%20Vol.%201/05%20WORLD$TAR%20MONEY.opus
```

### Making your own
1. Create a Pastebin account
1. Start creating a new paste (can be unlisted, but should not be private)
1. Paste `#EXTM3U` into the document, press Enter
1. Paste `#PLAYLIST:` into the document - type a name for your playlist, then press Enter
1. In the media_player, find a song that you would like in the playlist - right click it, then click "Copy Link"/"Copy Link Address"
1. Paste this into the Pastebin document, then press Enter
1. Repeat these 2 previous steps until all songs have been added
1. Save your Paste, then open it - the code for this paste will be after `https://pastebin.com/` in the URL. For example, the URL of `https://pastebin.com/ntNBc5E2` has a code of `ntNBc5E2`
1. Take this code and append it, with `&playlist=[code]` to the URL of media_player - it should look like: [https://ダフティ.ssh.surf?playlist=ntNBc5E2](https://ダフティ.ssh.surf?playlist=ntNBc5E2)
1. Your new playlist should appear at the top of the root folder