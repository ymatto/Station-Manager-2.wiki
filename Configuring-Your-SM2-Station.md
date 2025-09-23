Station Manager is designed to let you act as the owner of a netradio station that runs like a traditional AM/FM broadcast station. You define the shows that will run on your station, the playlist of music those shows will play, "who" will DJ those shows, and the schedule of shows 24/7.

You create your own netradio station by creating its own folder to hold your folders of music playlists. You may want to copy the `example/` folder as a template. You'll see that this folder contains a number of files and folders that are configured for quickly [getting up and running with an example station](https://github.com/ymatto/Station-Manager-2/wiki/Running-SM2-with-Docker).

Here's a breakdown of the contents of that folder, and then we'll split out the usage of each one in their own sections.

## Breakdown of Station Folder

Station Manager is quite flexible in how it is configured, but the easiest way to understand configuration is to start with the files and folders in the example station, which use use default names and paths. Here's what you'll find:

`docker-compose.yml` is the configuration file for Docker-based operation. It defines the right Liquidsoap and Icecast docker containers to use with SM2, configures shared ports for Icecast broadcast and Station Manager's telenet server, and configures shared volumes that Station Manager will need to work.

`icecast.xml` is the configuration file for the broadcast Icecast server that your listeners will connect to.

Three JSON configuration files are required by SM2 to run a station:

- `stationconfig.json` - The **station config** defines global parameters for the station and its icecast broadcast.
- `showconfig.json` - The **show config** defines parameters for each show your station will play.
- `showschedule.json` - The **show schedule** defines the schedule on which the various shows will play.

Three other JSON configuration files are **optional** to set up additional filtering options (omitting them simply disables filtering):

- `station_specials.json` - The **specials** defines special categories that tracks may meet
- `station_specials_reqs.json` - The **specials requirements** defines requirements for how often special tracks should play
- `station_nonrepetition_reqs.json` - The **non-repetition requirements** defines rules to avoid repeating similar tracks too often

**NOTE:** Different filenames can be used for all of the JSON config files above, letting you do things like configure multiple netradio stations in the same folder and run them with different instances of Station Manager. The filenames above are the defaults Station Manager will look for, but a different **station config** file can be specified as an argument to Station Manager, and that config file can in turn specify paths for other JSON configuration files.

The `music/` folder contains a set of example playlist folders with a few free-to-use mp3s, which are used by the default configuration files above. Your music doesn't have to be in this location; you can configure a different location in the **station config**.

The `log/` folder is the default location for a variety of station logs. Again, this location can be changed in the **station config**.

The `testfiles_archive/` is just a dumping ground for files used during development. You can probably ignore it.

## Docker Compose YAML (Required)

The docker compose file (`docker-compose.yml` by default) is a YAML file that handles bringing up Liquidsoap and Icecast and sets up the general operating environment for your station. It should be fairly self-explanatory for Docker users, but if you are setting up an SM2 station for the first time outside the example folder, there are a few things you **must update**.

Under the `sm2:` service's `volumes:`, you must update the path to where your Station-Manager-2 repo is located. It is the value before the colon, so you might change the default `../:/sm2` to something like `~/git/Station-Manager-2/:/sm2`.

Under the `sm2:` service's `environment:`, you will likely want to change the timezone that your station uses. This affects the interpretation of the show schedule's times, as well as the times you see in logs. So for example you might change the default `Etc/UTC` to something like `TZ=US/Central`

**NOTE:** If you want to create multiple stations broadcasting simultaneously, this is easily done by adding them as additional services. The `sm2:` section is one such service, which you can copy and modify, probably changing the main station config file path specified in the `command:` and changing the `ports:` which give access to SM2's telnet server (port must be specified in the **station config** file).


## Icecast XML (Required)

This is a standard Icecast configuration file. Most of the defaults are likely fine as a starting point, but there are a few things you **must update**.

Most importantly, you **must** change the source/relay-password and admin-password. Generate a pair of strong randomized passwords, and fill one in in place of `icecast_secret` and the other in place of `admin_secret`. The first of these will need to be entered for the `icecast_password` in your **station config** JSON file. The second you can keep if you want to connect to Icecast's admin page.

You likely will want to change the hostname from `localhost` to the host where users will connect to your station, such as `mysupergroovynetradio.fm`

Under `<!-- Test station -->` you'll find an alias that you likely will want to change. The `destination` (example is `/sm2_test.mp3`) is the path of your broadcast that is specified in your station config's `icecast_mount`. The `source` (example is `/sm2_test`) that provides a simplified URL that may improve handling in some media players. You can add additional aliases here if you want to have multiple stations broadcasting through your Icecast server.


## Station Config JSON (Required)

The **station config** (`stationconfig.json` by default) is a JSON object with the following possible keys. Keys with default values may be omitted, but keys that are REQUIRED must be specified in the file to successfully create a station.

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| showconfig_path         | String | `showconfig.json` | Path to the show config file to use
| showschedule_path       | String | `showschedule.json` | Path to the show schedule file to use
| playlists_root         | String | `music/` | Path to folder containing playlist folders to be identified by name for shows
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
| currentshow_path       | String | `logs/current_show.log` | Path to a file listing the currently-playing show. If set ot empty, no long is written
| telnet_server          | Boolean | `false` | If set to `true`, enables a telnet server to send manual commands to the station
| telnet_server_port     | Number | 1234 | Port where the server listens
| telnet_server_timeout  | Number | 60 | Seconds that an inactive telnet connection remains alive. Set to a negative number to keep it open indefinitely
| telnet_server_netmask  | String | "0.0.0.0" | Netmask for allowed telnet server connections
| announcements_path     | String | `announcements/` | Path to folder containing pre-recorded announcement audio files that may be referenced by filename
| tts_announcements_path | String | `/tmp/` | Path to folder where the TTS_server script is configured to write out audio files for use



## Show Config JSON (Required)

The **show config** (`showconfig.json` by default) is a JSON object containing a list of keys for each show.

Create an object for each show and name it with the key you will use to refer to each show in the show schedule (for example `Hiphop`).

Each show object in turn is defined by this list of keys. Keys with default values may be omitted, but keys that are REQUIRED must be specified in the file to successfully create a show.

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| playlist_path         | String | **REQUIRED** | Path to this show's folder of music within the `playlist_root` in the station config
| show_longname         | String | (empty) | Currently only used when writing out a log to the `currentshow_path`
| show_description      | String | (empty) | Currently not used
| DJ_voice              | String | (empty) | TTS voice to use for announcements during this show. If empty, the station's `default_voice` will be used
| signon_announcement   | String | (empty) | Voiceover text to speak when the show begins, or path to audio within the station's `announcements_path`
| signoff_announcement  | String | (empty) | Voiceover text to speak just before the show ends, or path to audio within the station's `announcements_path`
| shuffle_mode          | String | `songs` | Method of shuffling songs within the playlist folder (currently only `songs` is supported)


## Show Schedule JSON (Required)

The **show schedule** (`showschedule.json` by default) is a JSON array of show schedule entries. Each entry is a definition of a 24-hour day of programming, and can specify how that day is filled with shows, and when this particular profile of programming day is used (for example "on Mondays, Wednesdays, and Fridays").

Each show schedule entry is itself a object with the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| type        | String | `everyday` | Type of schedule this schedule entry. Currentl options are `everyday` (`days` key not used) and `daysofweek` (`days` key required)
| days        | Arra of Strings | **REQUIRED** (for `daysofweek`) | For `type` of `daysofweek`, the days of the week on which this show schedule entry applies, eg. `["Monday", "Wednesday", "Friday"]`
| show_hours  | Array of Numbers | **REQUIRED** | The hours of the day at which shows should change, eg. `[6, 12, 20]` would indicate that there should be a show change at 6am, noon, and 8pm. If `0` isn't specified, whatever show was playing at the end of the previous day will continue playing until the first indicated time.
| show_names  | Array of Strings | **REQUIRED** | The names of the shows (by their key name in the show config) that should start at the times indicated in `show_hours`. **This array must be of the same length as `show_hours`**, with each time corresponding to each show name here.

## Specials JSON (Optional)

The **specials** file (`station_specials.json` by default) is a JSON array of objects, each of which defines a special category that tracks may meet. Whenever a track plays, SM2 will see if that track matches any (or multiple) of these special definitions. On its own, this just provides a little analytical information in your logs, but it mostly becomes useful when used with the **specials requirements** later. If the specials file is missing, SM2 will not categorize tracks.

Each special object has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| name        | String | **REQUIRED** | The special's identifier used in logs and in the **specials requirements**
| rules       | Array  | **REQUIRED** | One or more rules objects, defined below

If multiple `rules` are specified for a special, **all** of them must be met for the track to meet the special.

Each of the `rules` objects has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| tag         | String | **REQUIRED** | An ID3 tag on the track to be matched, e.g. `artist` or `year`
| filter      | String | **REQUIRED** | One of a fixed list of supported filter types, listed below
| value       | String | **REQUIRED** | The value to use with the tag and filter, e.g. "10" used with "year" and "is year in the last years" to match tracks release in the last 10 years

Supported `filter` types:
- "is number equal to"
- "is number no less than"
- "is number no more than"
- "is string"
- "is string that includes"
- "is timestamp in the last seconds"  *(tag must be in unix time)*
- "is year in the last years"  *(tag must be YYYY format)*
- "is date in the last days"  *(tag must be YYYY-MM-DD format)*


## Specials Requirements JSON (Optional)

...

## Non-repetition Requirements JSON (Optional)

...



## Conclusion

This should give you the flexibility you need to define your own netradio stations.

The only thing left is making sure that your [Icecast configuration](https://github.com/ymatto/Station-Manager-2/wiki/Configuring-Icecast-for-Broadcast) is correct for your preferences.