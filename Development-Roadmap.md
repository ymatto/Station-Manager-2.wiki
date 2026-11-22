Below is an unsorted, unfiltered, *mostly-for-my-own-benefit* listing of possible additions and improvements for Station Manager, as well as tracking of important changes for the next release.

# In Work for Next Release

### Breaking changes
- ...

### Additions and improvements
- Webapp volume adjustment for in-browser streaming
- Webapp screen wake lock switch for mobile browsers
- Expanded HTTP endpoints
- `per_hour_maximum` (much like existing `per_hour_target`) to put a cap on plays of a special, whether in combination with a target or for a particular special you don't want to play too often
- Add configuration option to prefer to change shows at the end of a track (as current, normally) or always force a show change crisply at the hour mark
- Add configuration option to do station ID announcements right on the hour or (by default) at first track end after hour mark

# Roadmap Items

### Broadcast/play/source options

- Update to use improved `smooth_add` [per this](https://github.com/savonet/liquidsoap/pull/5678)
- More special requirement options
- Add to specials requirements and optional "priority" bool, high or low so the station can focus on first meeting the really important stuff.
  - Keep a separate list of specials_req_overdue_states (like current specials_req_priority_states) and if ay of those are set, match against that rather than the regular (low priority) list
- Actions feature
  - Basically allow specification of "do X whenever a track *like this* comes up"
  - A common "do" might be a "say" or maybe even a rewind
  - The "like this" would just be a special type
- Implement other schedule day types
  - "day-of-year?" for holidays and other special programming?
- Use crossfade() for smooth track transitions, although this will require reimplementing a lot of track-end handling
- Add configurable live input using a harbor
- Look into HLS as an alternative to Icecast
- Interface to YouTube streaming?

### Telnet server

- `get_state` or similar, to just get a big dump of what the control board is doing, possibly to populate a UI
- Server commands to record notes about currently-playing track
  - move to different playlist, upgrade/downgrade rating, problem with file, etc.
- Make sure there are a sufficient set of telnet commands to enable full external control
  - Allow turning off auto-DJ in config, and document
- Figure out how to hook an iPhone app or private webpage up to server commands for admin

### Configuration and logging

- Implement live config file reloading (with manual command, and ideally file-checking?)
- More controllable log levels, including figuring out how to control ffmpeg etc. logs
- Make log formatting more consistent, and clear on the source.
  - Maybe do indenting based on how "deep" the error is coming from?

### DJ/voice options

- When possible (ie. requested with a delay or at trackend) immediately generate TTS audio but only play it at requested time, rather than waiting until requested time to generate and play which incurs an effective delay of the length of the announcement
- Parse tags in 'say' strings
  - Perhaps things like %ct for "current track" or %cs for "current show"
  - Current/next show name, current track, track-1/2/3, time/day of week, etc.
- Automatically pre-generate static announcements from config rather than live each time?
  - As long as it doesn't have any of the above string tags
- Add `openai.speech` TTS option (or maybe https://elevenlabs.io/)
  - Probably implement above static announcement improvement first to avoid unnecessary openai API calls
  - https://developers.openai.com/api/docs/guides/text-to-speech
  - https://www.openai.fm/
- Add ability to announce track titles at certain non-hour points
  - Usage options: On request? Summary at the hour? When playing new or 5-star stuff?
- Maybe auto-announce tracks that are 5-star? (although I'm not sure it's int the metadata)
- Other TTS utilities for TTS_server to call
  - ... there don't seem to be any standards, and options seem very OS-linked...

### Code and station quality

- Smooth shutdown and restart
  - Should take the general shutdown and handle nicely, as well as offer telnet commands
  - Include voice announcement when it's happening
- Add a function to do a "fadeout"
  - Do a playover of some silence that will happen immediately
  - Going to need an additional smooth_add that fully mixes the main source down
  - Use that to fix up show changes in the 10-minute case
- Create crisp modules with proper API definition between them (functions and/or terminal commands)
  - Make autoDJ and its showschedule.json modular - station can be run with external logic without it
  - Use %ifdef to make autoDJ optional?
- Look into automatic level-setting (the LS book claims it's possible?)
  - Probably to be used with something like RSgain
- Use reload and reload_mode ("watch"?) options on playlist to hopefully allow automatic updating without restarting stations
- Try docker config making multiple calls to a single container to run multiple programs more efficiently
- Consider replacing a bunch of separate refs about a show with a single show ref with "methods"
  - LS book page 66
- Some of the regular checking might be simpler using `thread.when`
  - LS book page 76
- Consider some named arguments to functions for clarity, maybe some default values
  - LS book page 57+

# Station Manager 3 Planning

- Add separate private http control endpoints to allow external control, match telnet commands
  - How to protect some endpoints and make others public?
- Database-based playlisting, rather than Liquidsoap playlists
  - More control of track selection to meet requirements
  - Ability to add fixed hourly schedules
  - More control of randomness
  - Ability to play albums/mixes
  - No latency issues with check_next
  - Control logic can move out of Liquidsoap
- Separate media logic (Liquidsoap) from control logic (Rust? something else?)
