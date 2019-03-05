## Container Format
In all my tests MPEG-TS was the only format which worked for piping. All other formats ended up in A/V sync problems, or non monotonically errors.

## Codecs
**MPEG-TS** is very selective when it comes to supported codecs. 
### Video:
The only lossless video codec is **dirac (VC-2)**. This one is quite interesting, but has not been tested extensively, because it consumes up to 5 times as much CPU power compared to MPEG2. On current hardware this shouldn't be a problem, but in the cloud it can be.
**H264** is also supported, but is more complex, often needs a lot of CPU power and has often caused problems during testing.
**MPEG2**, on the other hand, is quite an old codec, but robust, fast and uncomplicated. It also supports I-frame only, so the decoder doesn't have to calculate DTS. If the bitrate of this codec is high enough, it should give a good result. And since we don't create physical files, high bitrate (large files) is not an issue.

### Audio:
Here we also have a small selection. There would be **AAC**, but similar to h264 it is quite complex and leads to errors faster. **MP2** is a quite frugal codec and can be taken, it was also part of the earlier version of ffplayout. But if we need live sources, we can have header problems with it.
**s302m** is listed as experimental in ffmpeg, needs `-strict -2`, but is otherwise a lossless audio codec and doesn't need too much power. Live sources don't cause any problems with this either.

### Summary:
A combination of **MPEG-TS** as container, **MPEG2** as video- and **s302m** as audio codec is currently the best choice for ffplayout, for pre-compressing. This gives us a good compromise between quality, performance and stability.