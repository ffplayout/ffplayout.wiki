It is possible to loop single clips in playlist. For this you have to set the `out` value in playlist higher then the clip duration.

For example:

```JSON
{
	"in": 0,
	"out": 80,
	"duration": 22,
	"source": "example_clip.mp4"
}
```
this will loop the clip 4 times and cut it by total length of 80 seconds.

**Warning**: ffmpeg (4.2) cannot loop a clip with `-stream_loop` and seek in with `-ss` as input parameter. So the `in` value from playlist will be ignord.
