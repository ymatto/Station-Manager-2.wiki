While Station Manager 2 can be configured for use with locally-installed Liquidsoap and Icecast, the easiest and best way to use Station Manager is with Docker so it can rely on known-good and cross-platform access to Liquidsoap and Icecast.

## Running the Example Station

To create a station in Station Manager 2, you will put all of your configuration folders in their own folder along with a docker compose file that will handle the rest. This repo includes an `example/` folder containing a simple and fully-configured example netradio station that you can start up with a single docker command. Let's run that station first to see how it feels.

First, of course make sure you have Docker installed on the machine that will run the station.

Then, just run the following in the `example/` folder:

```console
docker compose up --abort-on-container-exit
```

This should automatically pull down the right Liquidsoap and Icecast containers and use them to run Station Manager using some the example configuration files.

**That's it - you're up and running!**

You should start seeing SM2 logs in your terminal. To listen, using the default example configuration, point your netradio player at [http://localhost:8000/sm2_test](http://localhost:8000/sm2_test) and you'll hear some example tunes playing (courtesy of the awesome dudes at the creative commons-licensed [Dusted Wax Kingdom](https://dustedwax.org/) label).

Ctrl-C to kill the entire configuration.

## Running Your Own Station

When you're ready to create your own netradio station, you'll put a set of configuration files in a folder of your choosing and run the docker compose there.

Probably the easiest starting point is to just copy the `example/` folder someplace convenient outside of the `Station-Manager-2` repo folder (perhaps your own github repo to back up and version control your own station's configuration). That done, see [Configuring Your SM2 Station](https://github.com/ymatto/Station-Manager-2/wiki/Configuring-Your-SM2-Station) to learn how to modify the configuration files to suit.

To start up your station, you'll run the docker compose **within the station's folder**, *not* the `Station-Manager-2` folder. But first you will need to [configure some files in the station folder](https://github.com/ymatto/Station-Manager-2/wiki/Configuring-Your-SM2-Station) for your station. Once that's all set up though, running is just a matter of simple Docker commands.

When you're first getting things set up, or for debugging, the command mentioned above will do a single run of the station in the foreground so you can see the results in your terminal and easily kill it. Here it is again.
```console
docker compose up --abort-on-container-exit
```

If you want to play around with a special Docker configuration for testing, you can use this to run the station with an alternative docker compose file for testing (here `test-docker-compose.yml` as an example).
```console
docker compose -f test-docker-compose.yml up --abort-on-container-exit
```

Once things are all set up and you're ready for normal production deployment, this command will run the station in the background. You can monitor and start/stop it in Docker Desktop.
```console
docker compose up -d
```

## Running the TTS Server

SM2 also includes an optional `TTS_server.rb` script in the `TTS_server` folder to enable automated voice synthesis for your station's DJ. This script must be run separately from the core docker compose setup. To use the default config (which is used for voice announcements in the example station), just run `TTS_server.rb` within its folder.

```console
./TTS_server.rb
```

([Read more about the TTS Server here.](https://github.com/ymatto/Station-Manager-2/wiki/Using-TTS-Server))


## Monitoring Your Station

You can pull up the Icecast broadcast status page at [http://localhost:8000/status](http://localhost:8000/status) to see stats, get playlist links, etc.


## Next Step

Now that you've got your radio station equivalent of "hello world" (or maybe "[good mooooorning, vietnam](https://www.youtube.com/watch?v=khZq6JKVnlk)"), you can move on to [configuring your SM2 station](https://github.com/ymatto/Station-Manager-2/wiki/Configuring-Your-SM2-Station).