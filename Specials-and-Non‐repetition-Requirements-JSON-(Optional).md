Beyond the basic [station configuration JSON](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)), Station Manager optionally lets you provide three additional JSON config files to enable its **playlist filtering features** based on defining "specials" and various "requirements".

In short, these files give you more control over the tracks played by your shows from their playlists rather than lying on pure random selection. They let you give targets to your station's playback like:

- Play at least 2 recently-added tracks per hour
- Play at least 1 track released before 1999 per hour
- Play at least 3 top-rated tracks during the duration of this show
- Don't play the same track twice in a row
- Don't play 2 tracks from the same album within 3 hours of each other

The `example` folder includes example files which you can modify for your own station – or simply omit them from your station's folder if you don't want to use the filtering features.

## A Few Comments on ID3 Tag Metadata

Before we break down usage of the 3 JSON files, some important words about ID3 tag metadata.

**SM2's filtering features all make use of the ID3 tag metadata written into your tracks**. Just about any ID3 tag on your tracks can be used to define requirements like the above, so the more metadata that you maintain on your music library the better!

You may even want to **consider adding additional metadata to your tracks** that isn't normally there, so you can use those tags for filtering. There are a variety of ID3 tagging tools that let you apply tags directly to files (see below).

While the [ID3 specification](https://id3.org/id3v2.3.0) has a long list of predefined tags (technically called "frames"), don't feel like you have to use *only* these. ID3 also allows any number of user-defined tags (each called a "TXXX frame") that you can use without worrying about wiping out any pre-existing ID3 metadata – go crazy with custom TXXX tags! Station Manager will read those for filtering just like any other tag, and will interpret numbers (like unix timestamps) correctly. In fact, annoyingly, many media applications (like Apple's Music app) don't put some metadata like ratings or added dates into ID3 tags at all, meaning that you have to put that info into ID3 tags yourself if you want to use that information with Station Manager requirements.

**For example**, maybe you want to be sure to play tracks from the most recent batch that you added to your station. To do that, you might do something like this:

- For your station, define a special that looks for `"just_added"` and match when `"is string"` is `"true"`. Create a requirement to target at least 2 of this special per hour.
- Whenever you want to add new music, put your batch of new tracks into its own temporary folder
- Use an ID3 tag tool to apply the custom `"just_added"` tag to all of these files, all set to `"true"`
- Use the ID3 tag tool to remove the `"just_added"` tag from the existing files in your station's playlist folders
- Now move the files from the temporary folder into your Station Manager playlist folder(s)
- *Lather, rinse, repeat!*

**Some good ID3 tagging tools include:**
- [eyeD3](https://eyed3.readthedocs.io/en/v0.9.8/) I find to be the best command line tool for reliably and correctly setting ID3 tags. It's available via homebrew.
- [MP3TAG](https://www.mp3tag.de/en/) is a truly excellent and powerful GUI tool for viewing and setting ID3 tags, individually or in bulk. Its settings allow you to configure custom tags with their own "field" name (which uses ID3 TXXX frames).
- [Station Manager's `extras` folder](https://github.com/ymatto/Station-Manager-2/tree/main/extras) contains a couple of scripts that may help with some automated tagging. An Applescript exports tracks from Apple Music playlists and applies common Music tags as real ID3 tags. A shell script shows how to use eyeD3 to, for example, apply unix file modified times as ID3 tags.

> [!NOTE]
> **ID3's standard "year" and "date" tags often cause confusion**. By the current spec, "date" is supposed to be a MMYY and "year" a YYYY. Practically speaking, a large number of existing mp3 files have for a long time used "date" (as a YYYY) to capture the year the track was released (which is what "year" is *supposed* to be for now). The result is that most mp3 management apps treat "date" and "year" as the *same thing* (usually calling it "year") and are highly inconsistent about which (or both) they write to. SM2 is as inclusive as possible, trying to get a YYYY from both fields when either "date" or "year" is specified in a special, but defaulting to the one actually specified if there is any disagreement. **Using "year" in your specials is suggested**, even if you have many files that only have a "date" field set.

Okay, with that out of the way, let's look at the JSON files for setting up your station's filtering.

## Specials JSON

The **specials** file (`station_specials.json` by default) is a JSON array of objects, each of which defines a special category that tracks may meet. Whenever a track plays, SM2 will see if that track matches any (or multiple) of these special definitions. On its own, this just provides a little analytical information in your logs, but it mostly becomes useful when used with the **specials requirements** later. If the specials file is missing, SM2 will not categorize tracks.

There may be only a single specials file for the entire station, but different shows may or may not make use of any given special specified here. This is just the total set of track categories that matter for your station.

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


## Specials Requirements JSON

The **specials requirements** file (`station_specials_reqs.json by default) is a JSON array of objects, each of which defines a requirement for your station's playback of specials you defined above. Each requirement can configure when and how often tracks that match a given special definition are played **each hour**.

Rather than define a locked "clock" of different kinds of tracks across the hour, these requirements let your randomized playlists continue to drive your shows while adding some **minimum targets** for special play frequency that the station will do its best to hit. Every time a track ends, SM2 will look for a track that matches a special that will keep things on track to hit the hourly play targets.

A specials requirements file may be set for the entire station, individual shows, or both. Requirements set at the station level will be the default for all shows, and any requirements set at the show level will override requirements set at the station level.

Each special requirement object has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| special_name     | String | **REQUIRED** | The name of a special defined in your **specials** JSON
| per_hour_target  | Number | 0 | The target minimum number of plays of tracks matching this special, across each hour
| per_show_target  | Number | 0 | The target minimum number of plays of tracks matching this special, across the continuous length of this show, for each scheduled instance of the show
| try_top_of_hour  | Boolean | false | Setting this to true will attempt to play a track of this special as the first that starts after each hour
| try_show_start   | Boolean | false | Setting this to true will attempt to play a track of this special as the first of the show when it starts

**A few important things to note** when setting up your requirements:

Pay attention to how many `per_hour_target` requirements you're setting using 8-15 tracks per hour as a guide (depending how long your tracks tend to be). If you require too many plays, SM2 may end up scrambling to try to meet that requirement for the full hour and end up (by random chance) ignoring others – especially specials that are particularly rare.

You probably want to be careful about setting any `per_show_target` requirements. Generally `per_hour_target` requirements give you more precise control of the kind of music you play because the `per_show_target` applies across the full duration of the show, each time it plays. So for example if a show sometimes plays for 2 hours and sometimes for 6, the 2-hour instance will try to cram this requirement into a third of the time. Generally this requirement is useful when used lightly just to make sure that your show doesn't completely lack something (like maybe a classic track or two).

Overlapping requirements are fine! For example, maybe you want to target 4 plays per hour of tracks released in the last 5 years and also 2 plays per hour of tracks release in the last 2 years. If a track plays that was released last year, it will match *both* of these requirements, such that now only 3 plays of "last 5 years" and 1 play of "last 2 years" remains to be fulfilled during this hour.

If multiple requirements set `try_top_of_hour` to true, only one may be immediately fulfilled, but others will still tend to play soon after. SM2 will not try to find a single track that matches both requirements at once. This also applies if you've additionally specified `try_show_start` requirements.

Avoid requirements that can only be met by rare tracks in your playlist. SM2 randomly scans through potential next tracks, so a rarely-met requirement will result in a lot of scanning to find one. This not only creates undue load, it means that those tracks will probably play more often than you prefer. To avoid stream latency problems, by default SM2 will give up if it spends more than 2 seconds scanning potential next tracks without matching an overdue special requirement (this timeout is configurable with the [station's `trackcheck_timeout`](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)#station-config-json)).


## Non-repetition Requirements JSON

The **non-repetition requirements** file (`station_nonrepetition_reqs.json by default) is a JSON array of objects, each of which defines 
a requirement that each track must meet to avoid over-repeating something. An obvious non-repetition requirement might be to avoid playing the same track twice in a row – but SM2 lets you configure requirements based on any ID3 tag and a selection of timeframes.

A non-repetition requirements file may be set for the entire station, individual shows, or both. As with specials, requirements set at the station level will be the default for all shows, and any requirements set at the show level will override requirements set at the station level.

Each non-repetition requirement object has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| tag_name                | String | **REQUIRED** | The name an ID3 tag to check for repetition (including a "filename" option which is best used to indentify a specific track)
| dont_repeat_within_last | String | **REQUIRED** | One of a fixed list of timeframes during which this tag is not allowed to repeat

The list of available `dont_repeat_within_last` timeframes is:

- "track"
- "15 minutes"
- "30 minutes"
- "hour"
- "3 hours"
- "12 hours"
- "day"

Like the specials requirements, be mindful of avoiding requirements that become very difficult or impossible to fulfill. Once again, SM2 will give up if a requirement can't be fulfilled within 1000 attempts.