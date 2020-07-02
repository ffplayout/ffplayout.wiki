### 24/7 streaming

For 24/7 streaming you need to have for every day a playlist, let's say like this:
```
/playlist/2020/07/2020-07-01.json
/playlist/2020/07/2020-07-02.json
/playlist/2020/07/2020-07-03.json
/playlist/2020/07/2020-07-04.json
...
```
every playlist should have content for 24 hours.

When you setup up now your config: **playlist -> day_start** to your desirable time and **playlist -> length** to _24:00:00_, ffplayout will run endless (as long it gets always a new playlist). It will grab for every day a new playlist. For this use case
is also the **systemd service**.

### Partial playing on a day

When you want to have for example only 10 hours long playlist, and playing them from _10:00_ to _20:00_ o clock, it will not work automatically, for that you need a cronjob.

### Playlist as argument

A third scenario is, when you pass a playlist as argument to ffplayout:

```
./ffplayout.py -p playlist.json
```
In this case, ffplayout will loop the playlist endless.