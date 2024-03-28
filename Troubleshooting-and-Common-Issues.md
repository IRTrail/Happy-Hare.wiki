# ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Got problems? Here are some common solutions.  

## Klipper Issues
### Timer too close
This is generally from having the gear stepper microsteps set too high. It should match up with the extruder, in ideal circumstances. 16 microsteps is plenty for the extruder and gear. If you still get `Timer Too Close` errors, try setting your gear stepper to 8 microsteps.

Github user Dendrowen (our beloved Blobifier dev) also provided these steps ([from discord](https://discord.com/channels/460117602945990666/909743915475816458/1222875626231566396)):
- Decrease load (webcams, plugins, etc..)
- Check load: https://www.klipper3d.org/Debugging.html#generating-load-graphs
- Check wiring
- Replace rPi
- Increase Pi voltage to 5.1V
- Replace SD card