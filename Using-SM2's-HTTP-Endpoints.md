Station Manager uses Liquidsoap's built-in HTTP endpoint capability to give you or webapps simple access to data from your running netradio station. These endpoints are all located on a particular port that you specify in your [station config](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)), each with its own path, for example:

`http://localhost:1080/cover`

The current list of endpoints is:
- `cover/` returns the album artwork of the currently-playing track, if present
- `nowplaying/` returns a JSON object of the primary pieces of metadata on the currently-playing track
- `recent/` returns a JSON object of the primary pieces of metadata on the most recently-played tracks, with the number of tracks optionally specified in your station config (default of 20)