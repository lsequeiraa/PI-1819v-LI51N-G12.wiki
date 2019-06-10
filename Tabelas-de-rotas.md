
Tabela de rotas

|RESOURCE | METHOD | URI| Query|Body | ACTION/DESCRIPTION|OUTPUT|
|-|-|-|-|-|-|-|
|ARTISTS  |GET|/artists|String-Artist int-limit int-page|n/a| Gets info about an Artist|GetArtist|
|ALBUMS|GET|/artists/{mbid}|String-Artist int-limit int-page|n/a| Gets info about an Artist|GetArtistTopAlbums|
|ALBUMS|GET|/album/{mbid}|n/a|n/a| Gets info about an album|GetAlbum|
|PLAYLIST|POST|/playlists|n/a|String name String description| Create playlist, adding a name and a description|Playlist object|
|PLAYLIST|PUT|/playlists/{pid}|n/a|String name String description| Edits playlist, changes name and description|Playlist object|
|PLAYLIST|GET|/playlists|n/a|n/a|Lists all playlists|Collection of Playlist object|
|PLAYLIST|GET|/playlists/{pid}|n/a|n/a| Gets info about a playlist|Playlist object|
|PLAYLIST|PUT|/playlists/{pid}/track/music|n/a|String artist String name|Adds a track to a playlists|Playlist object editable information|
|PLAYLIST|DELETE|/playlists/{pid}/track/{mbid}|n/a|n/a|Removes a track from a playlist|Playlist object|


* Para mais informação sobre outputs consulte a [Tabela de Outputs](https://github.com/lsequeiraa/PI-1819v-LI51N-G12/wiki/Tabela-de-Outputs)