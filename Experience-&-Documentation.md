In October 2025, I started researching and evaluating different concepts to attach a sensor to my Ferraris power meter. It quickly became apparent that detecting the change in reflection from the red marker on the rotating disc is much more challenging in practice than it initially seems. Many approaches using discrete components and custom circuits appeared either too complex to build or difficult to reproduce and adjust.

Therefore, I opted for a pragmatic approach using ready-made modules like those based on the TCRT5000. In the project description at https://github.com/jensrossbach/esphome-ferraris-meter, I found a promising solution combining simple hardware with clever software. Since I intended to integrate it with Home Assistant and already had positive experiences with ESPHome, this seemed like a good fit.

Next was finding a suitable mount and attachment. Popular 3D printing platforms offer numerous enclosures for the TCRT5000 modules. After a few test prints, it became clear that variations in component dimensions and assembly usually require minor mechanical adjustments or model modifications. Overall, I quickly printed a suitable case. For mounting, I use simple rubber bands and small 3D-printed hooks. Compared to adhesive tape, this allows fine adjustment without leaving marks on the Plexiglas cover.

The software was easy to configure following the instructions and was loaded onto an ESP8266 Wemos D1 Mini, running nearly immediately. The first necessary modification was correctly defining the ADC pin. For the Wemos D1 Mini and the current ESPHome version (202511), "_**A0**_" must be used. "_**GPIO17**_" **did not work** for me.

However, calibration initially failed because there was no sufficient min/max difference to produce valid readings. To diagnose this, I wrote a small monitor program that logs ADC raw values on every change and continuously updates min/max values. This showed that even with optimal position and trimpot adjustment, the default `min_level_distance` of "6" could not be reached. The values hovered steadily between about 50-51 and 54-55, though transitions at the marker were clearly detectable.

I then lowered `min_level_distance` to 2.0. Although this small value seemed risky, calibration worked immediately thereafter and has remained stable for over a week.

The next steps are:

Monitoring long-term stability in operation,

Comparing measured values with precisely known loads,

Verifying the continuity and consistency of logged data with the meter's own readings.

Further experience and results will be documented here.