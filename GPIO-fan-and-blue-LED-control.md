The board's schematic shows the following useful GPIO Pin number assignments

Pin Number | Direction | Function
--- | --- | ---
2 | output | Blue LED
4 | input | Volume up button
5 | input | Volume down button
92 | output | Fan

I want the pointless blue LED off and the fan to be running. So I put the following code into `/etc/rc.local`
```bash
echo 2 > /sys/class/gpio/export
echo 92 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio2/direction
echo "out" > /sys/class/gpio/gpio92/direction
echo 0 > /sys/class/gpio/gpio2/value
echo 1 > /sys/class/gpio/gpio92/value
```