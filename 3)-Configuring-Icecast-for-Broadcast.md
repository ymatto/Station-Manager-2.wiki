The Station Manager script expects to stream audio to an Icecast server for broadcast. The Icecast server needs to be configured to match the icecast parameters defined above, including password and port of the listen-socket. Generally an fairly standard `icecast.xml` configuration file can be used. An example is provided that works with the included `docker-compose.yml` setup and may serve as a good basis for modification.

Of note, you can broadcast *multiple* Station Manager netradio stations through your single Icecast server, as long as they each have their own `icecast_mount` (as specified in the station config).

For other options, see the [documentation for Icecast](https://icecast.org/docs/).