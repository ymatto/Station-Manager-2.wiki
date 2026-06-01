The majority of Station Manager 2 is implemented using the audio/video streaming language [Liquidsoap](https://www.liquidsoap.info/). This page is intended to provide a little more of an under-the-hood look at that implementation that provides a better starting point than just staring at the code and comments.

If you're a video-oriented learner, you might want to jump straight to [this overview presentation (YouTube)↗](https://www.youtube.com/watch?v=7f9pOBlxVpg) that I gave at the [Liquidshop 6](https://www.liquidsoap.info/liquidshop/6/) virtual conference.

## Station Manager's Architecture

A good way to think about Station Manager's architecture is as a system of three layers, like this:

![The SM2 system](https://stationmanager.tech/assets/images/sm2_ls_architecture.png)

### Data Layer

Station Manager pulls in your JSON configuration files at startup, loading them into internal station data that is available to the rest of the code. Things like the station's state, play history, and what's currently playing are also tracked internally for various purposes.

### Logic Layer

The logic of Station Manager has two major components.

An **Auto DJ Loop** runs continuously and is responsible for managing the overall flow of your station. Most notably, it is responsible for changing shows at the appropriate times during the day across the week, and handling all of the details around those switchovers, like timing of the switchover to be conscious of when tracks end, and signoff/signon announcements. It also handles things like station ID announcements on the hour, if configured. Ultimately it does these things by putting commands into a queue that is handled by the second major component of Station Manager's logic.

A **Command Loop** runs continuously in parallel to the Auto DJ Loop, and strictly manages the ordering and timing of commands that need to happen. Commands are added to the queue not just by the Auto DJ Loop, but also by the telnet server commands that Station Manager offers – so users can manually do much the same things as the Auto DJ logic. Two command queues are maintained, one for commands that should happen at a specific time, and one for commands that should happen at (or delayed from) the end of the currently-playing track.

Each command that can be put into the command queues is wired up to control the final layer of Station Manager's logic, the sources.

### Sources Layer

Liquidsoap code is written in terms of "sources", which are streams of audio/video data of various kinds. Station Manager builds up its final broadcast output from a layering of sources with different jobs.

First, a **show source** is created from a randomized playlist of the different music folders that you configure for your station. That source can be controlled to do things like skip, rewind, or push requests into the queue. To implement [specials and non-repetition requirements](https://github.com/ymatto/Station-Manager-2/wiki/Specials-and-Non%E2%80%90repetition-Requirements-JSON-(Optional)), this source checks each new track to be added to the queue to ensure that it will help contribute to meeting the requirements, kind of like a DJ flipping through a stack of records for *just the right thing*.

Next, the show source is wrapped into an **output source** that adds the ability to composite in the DJ's voice when required, or pause overall playback.

To keep things memory-efficient, show sources and output sources are cached so that they don't need to be recreated each time a new show starts.

The current output source is wrapped into a **broadcast source** that can be dynamically switched when the show changes, and this is then sent to `output.icecast` which creates the final stream that is sent to the external Icecast server, and on to your listeners!