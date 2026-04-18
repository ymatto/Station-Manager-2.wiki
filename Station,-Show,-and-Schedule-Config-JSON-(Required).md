The **station config**, **show config**, and **schedule config** JSON files work together to define the basic parameters of your netradio station. With them, you define things like how your station will broadcast via Icecast, what shows will play (from your playlist folders), and what your schedule of shows across the day and week will be. It even lets you set up custom announcements to play when shows start and end, and at each hour.

The example files in the `example` folder should give you a good start for a fully-configured station. Read on below for a full definition of all of the parameters you can set.


## Station Config JSON

The **station config** (`stationconfig.json` by default) is a JSON object with the following possible keys. Keys with default values may be omitted, but keys that are REQUIRED must be specified in the file to successfully create a station.

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| showconfig_path         | String | `showconfig.json` | Path to the show config file to use
| showschedule_path       | String | `showschedule.json` | Path to the show schedule file to use
| playlists_root          | String | `music/` | Path to folder containing playlist folders to be identified by name for shows
| specials_path           | String | `station_specials.json` | Path to definition of classifications for "special" tracks (if any)
| specials_reqs_path      | String | `station_specials_reqs.json` | Requirements for playing special tracks (if any)
| nonrepetition_reqs_path | String | `station_nonrepetition_reqs.json` | Requirements for avoiding repetition of tracks matching metadata criteria (if any)
| trackcheck_timeout      | Number | 2.0 | Timeout (in seconds) for searching for a track that matches specials and non-repetition requirements. Making this too long may create latency problems in broadcast
| icecast_name            | String | (empty) | Name used in Icecast metadata
| icecast_description     | String | `A Station Manager 2 netradio station` | Description used in Icecast metadata
| icecast_genre           | String | (empty) | Genre used in Icecast metadata
| icecast_url             | String | (empty) | Station URL used in Icecast metadata. This may not end in the icecast_mount defined below if Icecast has been configured with an alias to the mount
| icecast_mount          | String | `radio.mp3` | Where the broadcast stream will be mounted at the Icecast host
| icecast_encoding        | String | `mp3_128k` | Audio format to use for Icecast broadcast to users. Must be one of: `mp3_320k`, `mp3_256k`, `mp3_192k`, `mp3_160k`, `mp3_128k`, `mp3_64k`, `vorbis_q3` (quality 3), `vorbis_q6` (quality 6)
| icecast_password       | String | **REQUIRED** | Password Icecast requires for input audio
| icecast_host           | String | `localhost` | Where station manager can find the Icecast host. If running dockerized, this will often be the mount name applied to the Icecast container
| icecast_port           | Number | 8000 | Port where Icecast communicates
| id_announcement        | String | (empty) | Text, or path to audio file within the station's `announcements_path`, used for hourly station IDs
| voice_type             | String | (empty) | The TTS handler used for announcements. If the voice_type is unsupported, announcements must be paths to prerecorded audio files rather than text to speak. Currently only `tts_server_macos` is supported, using the TTS_server script (see below)
| default_voice          | String | (empty) | Voice to specify to TTS handler, if the show has not specified one
| tts_server_endpoint    | String | `http:// host.docker.internal:3000 /say` | URL where you have configured the TTS_server script to listen, if a TTS handler has been specified for the voice_type
| log_path               | String | `logs/StationManager2.log` | Path to general running log from Liquidsoap. If set to empty, no log is written
| tracklog_path          | String | `logs/recent_tracks.log` | Path to a list of the most recently played tracks. If set to empty, no log is written
| tracklog_length        | Number | 12 | The number of recent tracks that will be listed in the log and at the `recent` http endpoint
| currentshow_path       | String | `logs/current_show.log` | Path to a file listing the currently-playing show. If set ot empty, no long is written
| telnet_server          | Boolean | `false` | If set to `true`, enables a telnet server to send manual commands to the station
| telnet_server_port     | Number | 1234 | Port where the server listens
| telnet_server_timeout  | Number | 60 | Seconds that an inactive telnet connection remains alive. Set to a negative number to keep it open indefinitely
| telnet_server_netmask  | String | `0.0.0.0` | Netmask for allowed telnet server connections
| http_endpoints         | Boolean | `false` | If set to `true`, enables http endpoints to get various data
| http_endpoints_port    | Number | 1080 | Port where the endpoints will be accessible
| cover_default_path     | String | (empty) | Path to an image file that will be served up on the `cover/` HTTP endpoint when the current track has no cover artwork. Note that if no path or a bad path is specified, the endpoint call will fail
| announcements_path     | String | `announcements/` | Path to folder containing pre-recorded announcement audio files that may be referenced by filename
| tts_announcements_path | String | `/tmp/` | Path to folder where the TTS_server script is configured to write out audio files for use



## Show Config JSON

The **show config** (`showconfig.json` by default) is a JSON object containing a list of keys for each show.

Create an object for each show and name it with the key you will use to refer to each show in the show schedule (for example `Hiphop`).

Each show object in turn is defined by this list of keys. Keys with default values may be omitted, but keys that are REQUIRED must be specified in the file to successfully create a show.

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| playlist_path           | String | **REQUIRED** | Path to this show's folder of music within the `playlist_root` in the station config
| show_longname           | String | (empty) | Currently only used when writing out a log to the `currentshow_path`
| show_description        | String | (empty) | Currently not used
| DJ_voice                | String | (empty) | TTS voice to use for announcements during this show. If empty, the station's `default_voice` will be used
| signon_announcement     | String | (empty) | Voiceover text to speak when the show begins, or path to audio within the station's `announcements_path`
| signoff_announcement    | String | (empty) | Voiceover text to speak just before the show ends, or path to audio within the station's `announcements_path`
| shuffle_mode            | String | `songs` | Method of shuffling songs within the playlist folder (currently only `songs` is supported)
| specials_reqs_path      | String | (empty) | Optional path to a specials requirements config file. These settings will override any station-level specials requirements for this show
| nonrepetition_reqs_path | String | (empty) | Optional path to a non-repetition requirements config file. These settings will override any station-level non-repetition requirements for this show


## Show Schedule JSON

The **show schedule** (`showschedule.json` by default) is a JSON array of show schedule entries. Each entry is a definition of a 24-hour day of programming, and can specify how that day is filled with shows, and when this particular profile of programming day is used (for example "on Mondays, Wednesdays, and Fridays").

Each show schedule entry is itself a object with the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| type        | String | `everyday` | Type of schedule this schedule entry. Currentl options are `everyday` (`days` key not used) and `daysofweek` (`days` key required)
| days        | Arra of Strings | **REQUIRED** (for `daysofweek`) | For `type` of `daysofweek`, the days of the week on which this show schedule entry applies, eg. `["Monday", "Wednesday", "Friday"]`
| show_hours  | Array of Numbers | **REQUIRED** | The hours of the day at which shows should change, eg. `[6, 12, 20]` would indicate that there should be a show change at 6am, noon, and 8pm. If `0` isn't specified, whatever show was playing at the end of the previous day will continue playing until the first indicated time.
| show_names  | Array of Strings | **REQUIRED** | The names of the shows (by their key name in the show config) that should start at the times indicated in `show_hours`. **This array must be of the same length as `show_hours`**, with each time corresponding to each show name here.

## Next Step

Once you've set up your station's Docker Compose YAML, Icecast XML, and these JSON files you should be ready to [run your station](https://github.com/ymatto/Station-Manager-2/wiki/Running-SM2-with-Docker#running-your-own-station).

But if you want to further tune how your shows play music, you might want to dig into the [Specials and Non-repetition JSON files](https://github.com/ymatto/Station-Manager-2/wiki/Specials-and-Non%E2%80%90repetition-Requirements-JSON-(Optional)).