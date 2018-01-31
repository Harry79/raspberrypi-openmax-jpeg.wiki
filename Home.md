# Welcome to the raspberrypi-openmax-jpeg wiki!

The goal was to capture a time series with a Raspberry Pi camera using C/C++ to have the input images which can be combined to a HDR image.

I found OpenMAX is the way to go on the Raspberry Pi. Thanks to gagle's raspberrypi-openmax-jpeg I had an OpenMAX environment which was able to capture jpeg images.

# Pushing the exposure time to the extremes
The Camera Module v2 using the Sony IMX219 is capable of capturing up to 10 s exposures according to <https://media.readthedocs.org/pdf/picamera/latest/picamera.pdf>. The highest exposure I was able to capture is 4.2 s.

Unfortunately the exposure time is depending on the current frame rate. Setting a lower frame rate allows for a longer exposure.

On the other end---the shortest exposure I got was 9 &micro;s.


