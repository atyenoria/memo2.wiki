```
curl http://www.linux-projects.org/listing/uv4l_repo/lrkey.asc | sudo apt-key add -

#/etc/apt/sources.list
#deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/ jessie main

sudo apt-get update
sudo apt-get install -y uv4l uv4l-raspicam
sudo apt-get install -y uv4l-raspicam-extras
sudo service uv4l_raspicam restart
sudo apt-get install uv4l-server uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-dummy
sudo apt-get install -y raspi-config
sudo raspi-config

sudo reboot
```