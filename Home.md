![](https://stationmanager.tech/assets/images/station_manager_logo.png)

**Station Manager 2** is a system using [Liquidsoap](https://www.liquidsoap.info/) and [Icecast](https://icecast.org/) that makes it easy to set up and operate fully automated netradio stations.

Like a traditional radio station, your netradio station can include multiple "shows", which play different tracks out of folders of music you provide. Shows can be scheduled to play at different times of day, across the week, and you can use ID3 tags to make sure you're playing a profile of tracks that you want each hour. An automated DJ reads your show schedule and handles the details for you, including spoken announcements if you want. Or you can tell the DJ what to do manually via telnet server.

![The SM2 system](https://stationmanager.tech/assets/images/sm2_system.png)

The main logic of Station Manager 2 is a Liquidsoap script file, which reads your configuration, runs your playlist-based shows, and expects to output to an Icecast server for broadcast to the world. SM2 includes a Docker configuration to make it easy to spin up and maintain this full full netradio system.

Ready to give it a try? Start with [Installing SM2](https://github.com/ymatto/Station-Manager-2/wiki/Installing-SM2).

* * *

Want to get under the hood with Station Manager 2's code? See [How SM2 Works](https://github.com/ymatto/Station-Manager-2/wiki/How-Station-Manager-2-Works) or SM2's [Development Roadmap](https://github.com/ymatto/Station-Manager-2/wiki/Development-Roadmap).

Want a little more background about Station Manager 2? See the [Station Manager homepage ⤴](https://stationmanager.tech).
