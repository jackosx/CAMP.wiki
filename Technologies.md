### Explored So Far
- [OpenCV (Python)](#OpenCV)
- [ESP32](#ESP32)
- [MQTT](#MQTT)
- [Mosquitto](#mosquitto)
- [MIDI](#midi)

<a name="opencv">

## OpenCV
Used Python OpenCV to make basic broom MIDI instrument. Contour detection and min bounding box used to determine hand position on a red broom – was a little slow/unresponsive.

![](https://d1wuojemv4s7aw.cloudfront.net/items/0k1B423a1g18303W3Q30/Screen%20Recording%202018-10-29%20at%2012.50%20PM.gif?X-CloudApp-Visitor-Id=3197085&v=5ff8b9e0)

When thresholding images, it is easier to use the HSV color space rather than RGB. 

![HSV Cylinder](https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/HSV_color_solid_cylinder_saturation_gray.png/197px-HSV_color_solid_cylinder_saturation_gray.png)

A range of hue values is easier to set intervals in, as colors are intuitively distributed along 1 axis, as opposed to RGB which can be more difficult to interpolate in. One tricky issue can arise when trying to select a range of reds. These values wrap around the ends of acceptable values, so either [0-16] and [230-225] can be selected, or the colors can be inverted and a single strip of values in the middle of ~H can be selected.

 * [OpenCV Intro to Image Thresholding](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_thresholding/py_thresholding.html)
 * [OpenCV Intro to Contours](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html#contours-getting-started)
 * [OpenCV Contour Analysis](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_contours/py_contour_features/py_contour_features.html)
<a name="ESP32">

## ESP32
The ESP32 is a super cheap (less than $10) board designed for IoT applications. The board has 10 pins for capacitive sensing, which make for buttons that can be hidden away in ordinary objects. 
Tested ESP32 as MIDI controller over WiFi via MQTT.

![](https://makeradvisor.com/wp-content/uploads/2017/10/esp32-board-bg.jpg)

<a name="MQTT">

## MQTT

MessageQueue Telemetry Transport (MQTT) can be used to quickly pass message between out host machine/synthesizer and ESP32 instruments over WiFi. The the system is composed of multiple Clients and a Broker that distributes messages between them, as diagrammed below. See the [Official Protocol Overview](https://mosquitto.org/man/mqtt-7.html) for details on how these messages work.

![MQTT Diagram](https://s3.amazonaws.com/www.appcelerator.com.images/MQTT_1.png)

In our system, the instruments and synthesizer will be clients. The broker will run on a Raspberry Pi broadcasting as an Access Point. This allows the ESP32 boards to automatically connect to the system as long as the Pi is running nearby. _This is necessary because the Tufts network does not play nice with MQTT messages, so we use our own portable network_

<a name="mosquitto">

## Mosquitto

MQTT Broker. 

I had issues installing via home-brew – the install tries to symlink to sbin, which no longer exists by default in macOS. Was able to get it up and running by manually creating `sbin` and starting via launchctl with `$ brew services start mosquitto`.

<a name="midi">

## MIDI

Rather than playing back samples, CAMP will rely on additional software to synthesize MIDI messages to produce realistic instrument sounds. See a more in-depth explanation on the [MIDI page](https://github.com/jackosx/CAMP/wiki/MIDI).
