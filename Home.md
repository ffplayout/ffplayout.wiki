Welcome to the ffplayout wiki!

Here are some experience I make, while all the test I made:

* pre-encoding with mpeg2/mpgets is the most stable solution
  * rawvideo brings even less warnings, but video and audio runs out of sync
  * ismv runs relative smooth to, but same issue - runs out of sync
  * x264/mpegts could work, but I got more warnings and errors and it needs more CPU power
  * matroska have not bring good results to
* pre-encoding with minimum two threads works good, one thread brings errors
* over 24 hours playing it can happen that we get a time shift from around 5-14 seconds