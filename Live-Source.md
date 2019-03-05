There is two different types of **live source**:

### 1. Video from URL
Videos from url are videos where you can watch directly in browser or download, for example:

https://clips.vorwaerts-gmbh.de/big_buck_bunny.webm

This is less problematic, because most time it have a duration information and it is faster playable then a real live stream source. Of course avoid seeking because it can take to much time, so our buffer will underflow. 

### 2. Live Stream
Livestreams like over rtmp in general should be possible to grab and re- stream, but have in mind:
* it have no duration information
* seek is not possible
* a proper out point must be define
* it can only pre- compress in real time, that means we have no extra material in buffer
* because of the buffer problem there should come before and after the live source a normal clip to fill the buffer
 
 