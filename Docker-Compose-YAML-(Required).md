The docker compose file (`docker-compose.yml` by default) is a YAML file that handles bringing up Liquidsoap and Icecast and sets up the general operating environment for your station. It should be fairly self-explanatory for Docker users, but if you are setting up an SM2 station for the first time outside the example folder, there are a few things you **must update**.

Under the `sm2:` service's `volumes:`, you must update the path to where your Station-Manager-2 repo is located. It is the value before the colon, so you might change the default `../:/sm2` to something like `~/git/Station-Manager-2/:/sm2`.

Under the `sm2:` service's `environment:`, you will likely want to change the timezone that your station uses. This affects the interpretation of the show schedule's times, as well as the times you see in logs. So for example you might change the default `TZ=America/Chicago` to your own local timezone's [TZ identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

> [!NOTE]
> If you want to create multiple stations broadcasting simultaneously, this is easily done by adding them as additional services. The `sm2:` section is one such service, which you can copy and modify, probably changing the main station config file path specified in the `command:` and changing the `ports:` which give access to SM2's telnet server (port must be specified in the **station config** file).

## Next Step

Now, see how to configure your [Icecast XML](https://github.com/ymatto/Station-Manager-2/wiki/Icecast-XML-(Required)).