Notes on converting Morpheus source materials


Converting 30i camera footage:
```
ffmpeg -i "D:\Converted Morpheus Files\Jaz video disc 31\grace box.mov"  -vf yadif=1 -c:v ffv1 -c:a flac  "D:\Converted Morpheus Files\Jaz video disk 31 converted\grace box.mkv"
```
outputs a 640x200 (line doubled to 640x400) at 30fps