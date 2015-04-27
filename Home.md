Welcome to the simple-image-annotation wiki!

- Trim video with avconv

```avconv -i GOPR0050.MP4 -ss 00:00:26 -t 00:00:40 -an -codec copy GoProRED.MP4```

- Note: ```-an``` deletes the audio

- Convert video to frames with avconv

```avconv -i GoProRED.MP4 -b 64k 'videofolder/videoframe%d.jpg'```