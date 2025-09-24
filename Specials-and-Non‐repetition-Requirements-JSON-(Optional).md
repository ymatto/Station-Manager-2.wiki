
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
