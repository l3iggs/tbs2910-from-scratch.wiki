The board's schematic shows the following useful GPIO Pin number assignments

GPIO Pin | Direction | Function
--- | --- | ---
2 | output | Blue LED
4 | input | Volume up button
5 | input | Volume down button
92 | output | Fan

I want the pointless blue LED off and the fan to be running. So I put the following code into `/etc/rc.local`
```bash
#fan on
PIN=92
echo $PIN > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio${PIN}/direction
echo 1 > /sys/class/gpio/gpio${PIN}/value

#light off
echo 0 >  /sys/class/leds/blue_status_led/brightness

#depending on how your kernel was compiled, the above might not work. Try this:
#PIN=2
#echo $PIN > /sys/class/gpio/export
#echo "out" > /sys/class/gpio/gpio${PIN}/direction
#echo 0 > /sys/class/gpio/gpio${PIN}/value

```