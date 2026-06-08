Station Manager uses Liquidsoap's built-in HTTP endpoint capability to give you or webapps simple access to data from your running netradio station. These endpoints are all located on a particular port that you specify in your [station config](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)), each with its own path, for example:

`http://localhost:1080/cover`

The current list of endpoints is:
- `cover/` returns the album artwork of the currently-playing track, if present (see note below)
- `nowplaying/` returns a JSON object of the primary pieces of metadata on the currently-playing track
- `recent/` returns a JSON object of the primary pieces of metadata on the most recently-played tracks, with the number of tracks optionally specified in your station config

> [!NOTE]
> Cover artwork must be jpg, gif, png, or webp format. If you're surprised to not see cover artwork when it seems to be set, you might be using iTunes/Apple Music. That app sometimes tends to store album artwork outside the file's ID3 tags in a separate location which Station Manager cannot read when all it has access to is the mp3 file. In the Music app, you may need to select the files and manually apply cover artwork to push it into the files' ID3 tags. Or there are some helpful applescripts out there to [identify](https://dougscripts.com/itunes/scripts/ss.php?sp=mxtrackswithoutembedded) files without embedded cover art and to [re-embed it](https://dougscripts.com/itunes/scripts/ss.php?sp=mxreembedartwork) on those files.

