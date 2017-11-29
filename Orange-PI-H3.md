# Hardware:
* **GPU**: [mali](https://github.com/fastogt/fastotv/wiki/ARM-Mali-400-MP2)
* **CPU**: Cortex-A7
* **Sound**: HDMI L/R Stereo
## OS:
* https://www.armbian.com/download/
* SDL2 video driver: X11

### Limitation:
* GPU can decode without freezes HD quality video
* CPU can decode without freezes SD quality video

## How to start:
* `xinit /usr/bin/fastotv`

# Tests:
* **codec**: hwaccel vdpau
* **test link**: [big_buck_bunny_1080p_h264](http://download.blender.org/peach/bigbuckbunny_movies/big_buck_bunny_1080p_h264.mov)
![big_buck_bunny_1080p_h264](http://fastotv.com/images/tests/orange_pi_h3/orange_pi_one_1080p_hd.jpg)