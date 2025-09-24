
## Specials JSON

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


## Specials Requirements JSON

The **specials requirements** file (`station_specials_reqs.json by default) is a JSON array of objects, each of which defines a requirement for your station's playback of specials you defined above. Each requirement can configure when and how often tracks that match a given special definition are played **each hour**.

Rather than define a locked "clock" of different kinds of tracks across the hour, these requirements let your randomized playlists continue to drive your shows while adding some **minimum targets** for special play frequency that the station will do its best to hit. Every time a track ends, SM2 will look for a track that matches a special that will keep things on track to hit the hourly play targets.

Each special requirement object has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| special_name     | String | **REQUIRED** | The name of a special defined in your **specials** JSON
| per_hour_target  | Number | 0            | The target minimum number of plays of tracks matching this special, across each hour
| try_top_of_hour  | String | false        | In addition to the `per_hour_target`, setting this to true will attempt to play a track of this special as the first after each hour

**A few important things to note** when setting up your requirements:

Pay attention to how many `per_hour_target` requirements you're setting using 8-15 tracks per hour as a guide. If you require too many plays for a requirement, SM2 may end up scrambling to try to meet that requirement for the full hour and end up (by random chance) ignoring others – especially specials that are particularly rare.

Overlapping requirements are fine! For example, maybe you want to target 4 plays per hour of tracks released in the last 5 years and also 2 plays per hour of tracks release in the last 2 years. If a track plays that was released last year, it will match *both* of these requirements, such that now only 3 plays of "last 5 years" and 1 play of "last 2 years" remains to be fulfilled during this hour.

If multiple requirements set `try_top_of_hour` to true, only one may be immediately fulfilled, but others will still tend to play soon after. SM2 will not try to find a single track that matches both requirements at once.

Avoid requirements that can only be met by extremely rare tracks. SM2 randomly scans through potential next tracks, so a rarely-met requirement will result in a lot of scanning to find one. This not only creates undue load, it means that those tracks will probably play more often than you prefer. SM2 will give up if it scans 1000 potential next tracks and none of them match an overdue special requirement.


## Non-repetition Requirements JSON

The **non-repetition requirements** file (`station_nonrepetition_reqs.json by default) is a JSON array of objects, each of which defines 
a requirement that each track must meet to avoid over-repeating something. An obvious non-repetition requirement might be to avoid playing the same track twice in a row – but SM2 lets you configure requirements based on any ID3 tag and a selection of timeframes.

Each non-repetition requirement object has the following keys:

| Key | Type | Default | Description
| :--- | :---: | :---: | :------------------------
| tag_name                | String | **REQUIRED** | The name an ID3 tag to check for repetition (including a "filename" option which is best used to indentify a specific track)
| dont_repeat_within_last | String | **REQUIRED** | One of a fixed list of timeframes during which this tag is not allowed to repeat

The list of available `dont_repeat_within_last` timeframes is:

- "track"
- "15 minutes"
- "hour"
- "3 hours"
- "12 hours"
- "day"

Like the specials requirements, be mindful of avoiding requirements that become very difficult or impossible to fulfill. Once again, SM2 will give up if a requirement can't be fulfilled within 1000 attempts.