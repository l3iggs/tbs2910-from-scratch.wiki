```
sudo apt-get install cpufrequtils
su -c 'echo GOVERNOR=\"ondemand\" > /etc/default/cpufrequtils'
sudo service cpufrequtils restart
```