ffplayout supports different types of outputs, let's explain them a bit:

## Stream
The streaming output can be used for ever kind of classical streaming. For example for **rtmp, srt, rtp** etc. Every streaming type, which are supported from ffmpeg should be working

### Multiple Outputs:
If you would like to have multiple outputs, you can add you settings to `stream_output:` after the address. Have only in mind, that your biggest resolution should be define in *processing** **width** and **height** and outputted with the first address in **stream_output**.

Here an example with tree outputs:

```yam
...
stream_output: >-
    -flags +global_header
    -f flv rtmp://127.0.0.1/live/big
    -s 1280x720
    -c:v libx264
    -crf 23
    -x264-params keyint=50:min-keyint=25:scenecut=-1
    -maxrate 2400k
    -bufsize 4800k
    -preset medium
    -profile:v Main
    -level 3.1
    -c:a aac
    -ar 44100
    -b:a 128k
    -flags +global_header
    -f flv rtmp://127.0.0.1/live/middle
    -s 640x360
    -c:v libx264
    -crf 23
    -x264-params keyint=50:min-keyint=25:scenecut=-1
    -maxrate 600k
    -bufsize 1200k
    -preset medium
    -profile:v Main
    -level 3.1
    -c:a aac
    -ar 44100
    -b:a 128k
    -flags +global_header
    -f flv rtmp://127.0.0.1/live/small
```



## Desktop
In desktop mode you will get your picture on screen. For this you need a desktop system, theoretical all platforms should work here. ffplayout will need for that **ffmpeg** and **ffplay**.

## HLS
In this mode you can output directly to a hls playlist. The nice thing here is, that ffplayout need less resources then in streaming mode.

## Custom
ffplayout has a modularized output system, which mean you can write your own output classes. Just create a python file in **ffplayout/output/** with an **output()** function in it. In this function you ca do what ever you want.

#### Activating Output
To use one of the outputs you need to edit the **ffplayout.yml** config, here under **out** set your **mode** and use the different ***_output** options. if you need it feel free to extend the config to your needs.