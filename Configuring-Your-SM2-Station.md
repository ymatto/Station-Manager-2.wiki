Station Manager 2 is designed to let you act as the owner of a netradio station that runs like a traditional AM/FM broadcast station. You define the shows that will run on your station, the playlist of music those shows will play, "who" will DJ those shows, and the schedule of shows 24/7.

You create your own netradio station by creating its own folder to hold your folders of music playlists. You may want to copy the `example/` folder as a template. You'll see that this folder contains a number of files and folders that are configured for quickly [getting up and running with an example station](https://github.com/ymatto/Station-Manager-2/wiki/Running-SM2-with-Docker).

Different filenames can be used for the configuration files, letting you do things like configure multiple netradio stations in the same folder and run them with different instances of Station Manager. The filenames used in `example`, described below, are the *defaults* Station Manager will look for, but the individual configuration pages will describe how to change them.

Here's a breakdown of the contents of the example station folder.

## The Station Folder

Station Manager is quite flexible in how it is configured, but the easiest way to understand is to start with the files and folders in the `example` station folder, which use use default names and paths. Here's what you'll find:

### Docker Compose YAML (Required)

`docker-compose.yml` is the configuration file for Docker-based operation. It defines the right Liquidsoap and Icecast docker containers to use with SM2, configures shared ports for Icecast broadcast and Station Manager's telenet server, and configures shared volumes that Station Manager will need to work.

[More on Docker Compose YML use](https://github.com/ymatto/Station-Manager-2/wiki/Docker-Compose-YAML-(Required)).

### Icecast XML (Required)

`icecast.xml` is the configuration file for the broadcast Icecast server that your listeners will connect to.

[More on Icecast XML use](https://github.com/ymatto/Station-Manager-2/wiki/Icecast-XML-(Required)).

### Station, Show, and Schedule Config JSON (Required)

Three JSON configuration files are required by SM2 to run a station:

- `stationconfig.json` - The **station config** defines global parameters for the station and its icecast broadcast.
- `showconfig.json` - The **show config** defines parameters for each show your station will play.
- `showschedule.json` - The **show schedule** defines the schedule on which the various shows will play.

[More on Station, Show, and Schedule Config JSON use](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)).

### Specials and Non‐repetition Requirements JSON (Optional)

Three other JSON configuration files are **optional** to set up additional filtering options (omitting them simply disables filtering):

- `station_specials.json` - The **specials** defines special categories that tracks may meet. This is specified for the station as a whole.
- `station_specials_reqs.json` - The **specials requirements** defines requirements for how often special tracks should play. You can specify one of these for the station as a whole, individual shows, or both.
- `station_nonrepetition_reqs.json` - The **non-repetition requirements** defines rules to avoid repeating similar tracks too often. You can specify one of these for the station as a whole, individual shows, or both.

[More on Specials and Non-repetition Requirements JSON use](https://github.com/ymatto/Station-Manager-2/wiki/Specials-and-Non%E2%80%90repetition-Requirements-JSON-(Optional)).

### Folders (Configurable)

The `music/` folder contains a set of example playlist folders with a few free-to-use mp3s, which are used by the default configuration files above. Your music doesn't have to be in this location; you can configure a different location in the **station config**.

The `log/` folder is the default location for a variety of station logs. Again, this location can be changed in the **station config**.

The `testfiles_archive/` is just a dumping ground for files used during development. You can probably ignore it.

## Next Step

To understand how to set up your SM2 netradio station, proceed on to setting up your [Docker Compose YAML](https://github.com/ymatto/Station-Manager-2/wiki/Docker-Compose-YAML-(Required)).