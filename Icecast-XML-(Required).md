The Icecast configuration XML (default `icecast.xml`) is a standard Icecast configuration file. The main SM2 script expects to stream audio to an Icecast server for broadcast. The Icecast server needs to be configured via its `icecast.xml` file to match the icecast parameters that you defined in your [station config file](https://github.com/ymatto/Station-Manager-2/wiki/Configuring-Your-SM2-Station#station-config), including password and port of the listen-socket.

Most of the defaults are likely fine as a starting point, but there are a few things you **must update**.

Most importantly, you **must** change the source/relay-password and admin-password. Generate a pair of strong randomized passwords, and fill one in in place of `icecast_secret` and the other in place of `admin_secret`. The first of these will need to be entered for the `icecast_password` in your **station config** JSON file. The second you can keep if you want to connect to Icecast's admin page.

You likely will want to change the hostname from `localhost` to the host where users will connect to your station, such as `mysupergroovynetradio.fm`

Under `<!-- Test station -->` you'll find an alias that you likely will want to change. The `destination` (example is `/sm2_test.mp3`) is the path of your broadcast that is specified in your station config's `icecast_mount`. The `source` (example is `/sm2_test`) that provides a simplified URL that may improve handling in some media players. You can add additional aliases here if you want to have multiple stations broadcasting through your single Icecast server, as long as they each have their own `icecast_mount` (as specified in their respective station configs).

For other options, see the [documentation for Icecast](https://icecast.org/docs/).

## Next Step

Now, dig into using the core [Station, Show, and Schedule JSON files](https://github.com/ymatto/Station-Manager-2/wiki/Station,-Show,-and-Schedule-Config-JSON-(Required)).