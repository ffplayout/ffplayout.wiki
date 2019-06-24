## Here are some rules you should follow:
- don't mix frame rates, and use only those that are specified in the config
- do not use clips that cannot be pre-compressed faster than real-time (exception - see [URL/Live Source](https://github.com/ffplayout/ffplayout-engine/wiki/URL---Live-Source))
- avoid unnecessary filtering, which would take up more CPU power, prefer to spread your clips first
- use only the same aspect ratio
- do not mix interlace and progressive material (only progressive is best)
- be sure that all video clips has an audio line! (even when is just silents)
- the difference in source clips from audio and video duration should not be bigger then a second