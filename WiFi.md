For connecting to a WPA2-PSK network:
```bash
sudo apt-get install wpasupplicant firmware-realtek
su -c 'cat  > /etc/network/interfaces.d/wlan0 <<END
auto wlan0
iface wlan0 inet dhcp
        wireless-essid ${YOUR_NETWORK_SSID}
        wireless-mode ${YOUR_NETWORK_PASSWORD}
END'
sudo ifup wlan0
```