# raspberry pi 
## wifi
```
sudo sh -c "wpa_passphrase 5FWi-Fi-Free 5f98765432198 >> /etc/wpa_supplicant/wpa_supplicant.conf"
sudo /etc/init.d/networking restart 
sudo reboot
```

## raspi camera
```
sudo raspi-config
raspistill -o test.jpg
sudo bash -c "echo core_freq=250 >> /boot/config.txt"



pi@raspberrypi:~/janus-gateway $ cat /boot/cmdline.txt
over_voltage=0 sdram_freq=400 core_freq=250 dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait start_x=1 gpu_mem=128 disable_camera_led=0


pi@raspberrypi:~/janus-gateway $ cat /etc/modprobe.d/raspi-blacklist.conf
blacklist spi-bcm2708
blacklist i2c-bcm2708
blacklist snd-soc-bcm2708-i2s
blacklist snd_soc_wm8804



pi@raspberrypi:~/janus-gateway $ cat /boot/config.txt
# For more options and information see
# http://www.raspberrypi.org/documentation/configuration/config-txt.md
# Some settings may impact device functionality. See link above for details

# uncomment if you get no picture on HDMI for a default "safe" mode
#hdmi_safe=1

# uncomment this if your display has a black border of unused pixels visible
# and your display can output without overscan
#disable_overscan=1

# uncomment the following to adjust overscan. Use positive numbers if console
# goes off screen, and negative if there is too much border
#overscan_left=16
#overscan_right=16
#overscan_top=16
#overscan_bottom=16

# uncomment to force a console size. By default it will be display's size minus
# overscan.
#framebuffer_width=1280
#framebuffer_height=720

# uncomment if hdmi display is not detected and composite is being output
#hdmi_force_hotplug=1

# uncomment to force a specific HDMI mode (this will force VGA)
#hdmi_group=1
#hdmi_mode=1

# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
#hdmi_drive=2

# uncomment to increase signal to HDMI, if you have interference, blanking, or
# no display
#config_hdmi_boost=4

# uncomment for composite PAL
#sdtv_mode=2

#uncomment to overclock the arm. 700 MHz is the default.
#arm_freq=800

# Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c_arm=off
#dtparam=i2s=on
#dtparam=spi=on

# Uncomment this to enable the lirc-rpi module
#dtoverlay=lirc-rpi

# Additional overlays and parameters are documented /boot/overlays/README

# Enable audio (loads snd_bcm2835)
dtparam=audio=on
start_x=1
gpu_mem=512
core_freq=250



/opt/janus/bin/janus -F /opt/janus/etc/janus/




raspivid --verbose --nopreview -hf -vf --width 640 --height 480 --framerate 15 --bitrate 1000000 --profile baseline --timeout 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=127.0.0.1 port=8004
```


## ruby

```
sudo apt-get update
sudo apt-get install git-core
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
type rbenv
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash
sudo apt-get install build-essential libssl-dev libcurl4-openssl-dev libreadline-dev -y
rbenv install --list
rbenv install 2.3.1 -k
rbenv global 2.3.1
ruby -v


```


## gpio pi user permission error

```
sudo chown root.gpio /dev/gpiomem
sudo chmod g+rw /dev/gpiomem
```


## node

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash
source ~/.bashrc
nvm install  v4.4.7
```