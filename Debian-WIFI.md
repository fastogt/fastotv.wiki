### Create wifi authentication file: 
`wpa_passphrase ssid passphrase > /etc/wpa_supplicant.conf`

### Added wifi interface to autostart:
/etc/network/interfaces
`auto wlan0`
`iface wlan0 inet dhcp`
`wpa-conf /etc/wpa_supplicant.conf`

`reboot`