The TTS_server Ruby script gives your DJs an automatic voice, speaking various bits of text in a voice you choose.

Currently it only runs on a MacOS host, using the Mac's built-in "say" command. However, it should be easy to modify the script to add your own hanlder to the script for whatever TTS utility and host OS is most convenient for you. Essentially the script takes a request for speech from Station Manager and it must generate an audio file that it provides the path for back to Station Manager to play.

> [!NOTE]
> Use of the TTS_server is not required to use Station Manager. You can skip voice announcements altogether, or you can pre-record announcements however you wish and directly configure those files to be played in your station and show configs.

More documentation, including configuration, can be found in the `TTS_server` folder. You can use environment variables to configure the TTS server, although in most cases defaults can be used.