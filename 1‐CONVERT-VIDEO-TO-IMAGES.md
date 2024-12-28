
##USE THIS COMMAND TO CONVERT VIDEO TO IMAGES

```
  ffmpeg -i /home/dsal/mohan/amns/mh.mp4 -vf fps=.2 /home/dsal/mohan/amns/images/mk_1_%04d.jpg
```


`-vf fps=.2 This specifies a video filter (-vf) to be applied to the input video.`

`Example---`

`0.1 fps: Approximately 6 frames per minute (1 frame every 10 seconds)`

`0.2 fps: Approximately 12 frames per minute (1 frame every 5 seconds)`

`0.3 fps: Approximately 18 frames per minute (1 frame every 3.33 seconds)`

`0.4 fps: Approximately 24 frames per minute (1 frame every 2.5 seconds)`

`0.5 fps: Approximately 30 frames per minute (1 frame every 2 seconds)`

`0.6 fps: Approximately 36 frames per minute (1 frame every 1.67 seconds)`

`0.7 fps: Approximately 42 frames per minute (1 frame every 1.43 seconds)`

`0.8 fps: Approximately 48 frames per minute (1 frame every 1.25 seconds)`

`0.9 fps: Approximately 54 frames per minute (1 frame every 1.11 seconds)`

`1 fps: Exactly 60 frames per minute (1 frame every 1 second)`

`2 fps: 120 frames per minute (1 frame every 0.5 seconds)`

`3 fps: 180 frames per minute (1 frame every 0.33 seconds)`

`4 fps: 240 frames per minute (1 frame every 0.25 seconds)`

`5 fps: 300 frames per minute (1 frame every 0.2 seconds)`