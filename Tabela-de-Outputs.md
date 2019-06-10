Tabela de Outputs

|Output| Type| Variable Name| Description|
|-|-|-|-|
|**_GetArtists_**|_**Object**_||_**Object with the following fields:**_|
||int|totalResults|Number of results/artists|
||**array**|**artists**|**Array with the following attributes:**|
||    String|name|Name of the artist|
||    String|mbid|Id of the artist|
||    int|listeners|Number of listeners|
|_**GetArtistsTopAlbums**_|_**Object**_||_**Object with the following fields:**_|
||int|totalResults|Number of results/albums|
||**array**|**albums**|**Array with the following attributes:**|
||    String|name|Name of the album|
||    String|mbid|Id of the album|
||    int|playcount|Number of times it was played|
||**Object**|**Artist**|**Object with the following fields:**|
||    String|name|Name of the artist|
||    String|mbid|Id of the artist|
|_**GetAlbum**_|_**Object**_||_**Object with the following fields:**_|
||    String|name|Name of the album|
||    String|name|Name of the artist|
||    String|mbid|Id of the album|
||    int|listeners|Number of listeners|
||    int|playcount|Number of times it was played|
||**array**|**tracks**|**Array with the following attributes:**|
||    String|name|Name of the track|
||    String|mbid|Id of the track|
|_**PlaylistObject**_|_**Object**_||_**Object with the following fields:**_|
||    int|id|Id of the Playlist|
||    String|name|Name of the Playlist|
||    String|Description|Description of the Playlist|
||int|totalDuration|Duration of all tracks in the Playlist|
||**array**|**tracks**|**Array with the following attributes:**|
||    String|name|Name of the track|
||    String|mbid|Id of the track|
||    int|duration|duration of the track|
|_**Collection of PlaylistObject**_|_**Object**_||_**Object with the following fields:**_|
||int|totalResults|Number of playlists|
||array|playlists|Array of PlaylistObjects|