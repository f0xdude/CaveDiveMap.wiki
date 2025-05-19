The app needs to detect the magnet on the wheel when it's closest and furtherst away from the phone. 

As shown on the photo below, the wheel must be mounted close to the upper left corner of the iphone ( the magnetometer sensor is there ).
https://github.com/f0xdude/CaveDiveMap/blob/main/Manual/front.jpg

Calibration is done by going to the settings section and pressing the "Detect Automatically" button below the threshold settings.
You can then go back to the main screen and spin the wheel with your fingers to see if new data points are being recorded on each revolution.

*update*:  Some models may not report consistent value for magnitude as it combines the axies.
Added setting to choose which axis to use for wheel rotation detection instead of magnitude ( sum of 3 axis ).

The wheel radius is also important for accurate distance measuring.
You can measure the wheel with a caliper/ruler and input that in the settings.

The settings section also displays the magnetic field strength if the automatic detection does not work.
You can manually set the high and low thresholds by turning the wheel so the magnet is closest to the phone to get high threshold.
Then turn the wheel so the magnet is furthest away from the phone and see the magnetic field magnitude. Set that to low threshold.

This will ensure the app detects each revolution of the wheel correctly.