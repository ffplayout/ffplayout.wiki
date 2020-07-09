ffplayout supports different types of outputs, let's explain them a bit:

## Stream
The streaming output can be used for ever kind of classical streaming. For example for **rtmp, srt, rtp** etc. Every streaming type, which are supported from ffmpeg should be working.

## Desktop
In desktop mode you will get your picture on screen. For this you need a desktop system, theoretical all platforms should work here. ffplayout will need for that **ffmpeg** and **ffplay**.

## HLS
In this mode you can output directly to a hls playlist. The nice thing here is, that ffplayout need less resources then in streaming mode.

## Custom
ffplayout has a modularized output system, which mean you can writ your own output classes. Just create a python file in **ffplayout/output/** with an **output()** function in it. In this function you ca do what ever you want.

#### Activating Output
To use one of the outputs you need to edit the **ffplayout.yml** config, here under **out** set your **mode** and use the different ***_output** options. if you need it feel free to extend the config to your needs (just have in mind, the on updates you have to manually update the config).