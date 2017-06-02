OS:
* https://www.armbian.com

common:
* https://www.reddit.com/r/OrangePI/comments/4e9cgx/notes_for_ubuntu_orange_pi_pc_and_orange_pi_one/
* https://forum.armbian.com/index.php/topic/1420-opengl-on-mali-gpu-bananapi-orangepi-pc-etc/
* https://forum.armbian.com/index.php/topic/1950-orange-pi-pc-plus-armbian-guitarix-guitar-effectprocessor/page-2
* https://www.mankier.com/4/fbturbo

wifi:
* https://askubuntu.com/questions/406166/how-can-i-configure-my-headless-server-to-connect-to-a-wireless-network-automati/406167#406167
* https://ellipsistechnology.wordpress.com/2016/07/27/orange-pi-lite-setup/
* https://askubuntu.com/questions/16584/how-to-connect-and-disconnect-to-a-network-manually-in-terminal

video mali:
* https://archlinuxarm.org/forum/viewtopic.php?f=33&t=5979
* http://www.orangepi.org/orangepibbsen/forum.php?mod=viewthread&tid=53
* http://linux-sunxi.org/Mali_binary_driver
* https://community.arm.com/graphics/f/discussions/3656/compiling-mali-400-r4p0-00rel1-driver-on-linux-archlinux-arm-how
* http://linux-rockchip.info/mw/index.php?title=3d2dAcceleration

`lsmod`
`modprobe mali`
`modprobe drm`
`modprobe mali_drm`
`modprobe ump`
`es2gears`
'es2_info'

audio:
* https://forum.armbian.com/index.php/topic/1960-guide-configuring-orange-pi-pc-for-analog-line-out-jack-audio-output-and-simultaneous-hdmi-output-with-software-mixing/
* http://www.alsa-project.org/main/index.php/Download
* http://ulyssesonline.com/2012/09/04/install-alsa-audio-driver-on-ubuntu/
* http://www.orangepi.org/orangepibbsen/forum.php?mod=viewthread&tid=582

`speaker-test  -D hw:0 -c2`

hdmi:
* http://www.orangepi.org/orangepibbsen/forum.php?mod=viewthread&tid=566