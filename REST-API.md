For developers willing to use the MuziekDownloader from their own applications, a REST API has been set in place.

## `/download` METHOD: POST
Create a new entry in the song entries Database, the following POST fields are available:
-song_identifier
- song_identifier : The id of the YouTube song. (Required)
- album = The name of the album.
- artist = The name of the artist.
- genre = The song's genre.
- artwork_url = An url to the song's artwork.
- track_number = The place of this track in the album.
- total_tracks = The amount of tracks in the album.
- track_title = The title of the song.
- year = The year the song was published.

If it succeeds the entry id will be returned.

## `<entry_id:int>/ajax/start_download`
Ask the server to start downloading that entry.

## `<entry_id:int>/ajax/status`
Ask the server the status of the current download of that entry:
- 0/None: No download has started for that song.
- 1/Pending : A download is taking place for that song.
- 2/Done : The download has been done successfully and is available.
- -1/Error : There was a problem during the last download.

## `<entry_id:int>/ajax/download`
Once the entry download is available, you can find it here.