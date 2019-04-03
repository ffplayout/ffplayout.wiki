The buffer is an important part of **ffplayout**, it makes it possible to create a continuous stream.

The buffer connects the pre- and post ffmpeg process. It ensures that the post ffmpeg process is constantly fed with video material, so it is "pretended" that it is getting an infinitely long video file through the pipe.

The buffer should be large enough to allow the pre-ffmpeg process to easily switch to the new clip without running empty. If it is too big, however, it will be difficult to check the synchronization and be flexible enough if the playlist is still editable. We would also use a lot of Ram. A good value is 5 seconds.

Depending on the platform we have different buffer tools at our disposal. We tested **mbuffer**, **pv** and **pipebuffer**.
The best performance here is clearly **mbuffer**. In my test, over 24 hours, **mbuffer** caused about 8 seconds shift. **pv** already produces ~12 seconds and **pipebuffer** about 15 seconds.

**mbuffer** is only available for Linux, if you want to run **ffplayout** on Windows or macOS you need an alternative. For Windows, **pipebuffer** is certainly the easiest to use because it has no dependencies.