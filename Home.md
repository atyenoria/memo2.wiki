- wifi
```
sudo sh -c 'wpa_passphrase SSID PASSPHRASE >> /etc/wpa_supplicant/wpa_supplicant.conf'
sudo /etc/init.d/networking restart 
sudo reboot
```
