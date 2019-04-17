## Welcome to the ffplayout wiki!

ffplayout works in such a way that it uses an ffmpeg instance to edit video clips so that they all have the same format. Then these clips are pushed into a buffer and a second ffmpeg instance compresses the final stream and sends it to the destination server.

The buffer is constantly open, ensuring that the second ffmpeg instance assumes that it is receiving an infinitely long stream.

In Shell, the principle would be mapped to something like this:

```Bash
for i in *.mp4; do
   ffmpeg -i "$i" -s 1280x720 -c:v mpeg2video -b:v 50M -c:a s302m -strict -2 -ar 48k -f mpegts -;
done | pipebuffer -s 32000k | ffmpeg -i pipe:0 -c:v libx264 -c:a aac -ar 44100 -f flv rtmp://exmaple.org/live/stream
```

For information about workaround, pre- and post-compression and why I take some decisions, take a look in:

* [No Gos](https://github.com/jb-alvarado/ffplayout/wiki/No-Gos)
* [Copy Mode](https://github.com/jb-alvarado/ffplayout/wiki/Copy-Mode) 
* [Lossy vs. Lossless Pre-Compression](https://github.com/jb-alvarado/ffplayout/wiki/Lossy-vs.-Lossless-Pre-Compression)  
* [URL / Live Source](https://github.com/jb-alvarado/ffplayout/wiki/URL---Live-Source)
* [The Buffer](https://github.com/ffplayout/ffplayout-engine/wiki/The-Buffer)
* [Windows OS](https://github.com/jb-alvarado/ffplayout/wiki/Windows-OS)