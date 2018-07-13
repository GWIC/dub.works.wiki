Possibly necessary steps: https://wiki.matthiasbock.net/index.php/Logitech_C920,_streaming_H.264

Setup commands (as far as I know):
```
sudo apt-get install ffmpeg
sudo apt-get install vlc
sudo apt-get install screen
```

Command to stream: 
```
vlc v4l2:// --v4l2-fps=25 --v4l2-width=240 --sout '#transcode{vcodec=h264,vb=300,fps=25,scale=1,acodec=mp4a,ab=64,channels=2}:std{access=rtmp,mux=ffmpeg{mux=flv},dst=rtmp://ec2-18-188-68-214.us-east-2.compute.amazonaws.com/hls/stream'
```