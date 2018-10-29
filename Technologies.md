### Explored So Far
- [OpenCV (Python)](#OpenCV)
- [ESP32](#ESP32)
- [MQTT](#MQTT)
- [Mosquitto](#mosquitto)

<a name="opencv">

## OpenCV
Used Python OpenCV to make basic broom MIDI instrument. Contour detection and min bounding box used to determine hand position on bright blue broom – was a little slow/unresponsive.

![](https://d1wuojemv4s7aw.cloudfront.net/items/0k1B423a1g18303W3Q30/Screen%20Recording%202018-10-29%20at%2012.50%20PM.gif?X-CloudApp-Visitor-Id=3197085&v=5ff8b9e0)

 * [OpenCV Intro to Image Thresholding](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_thresholding/py_thresholding.html)
 * [OpenCV Intro to Contours](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html#contours-getting-started)

<a name="ESP32">

## ESP32
The ESP32 is a super cheap (less than $10) board designed for IoT applications. The board has 10 pins for capacitive sensing, which make for buttons that can be hidden away in ordinary objects. 
Tested ESP32 as MIDI controller over WiFi via MQTT

![](https://makeradvisor.com/wp-content/uploads/2017/10/esp32-board-bg.jpg)

<a name="MQTT">

## MQTT

MessageQueue Telemetry Transport (MQTT)

![MQTT Diagram](https://s3.amazonaws.com/www.appcelerator.com.images/MQTT_1.png)

[Official Protocol Overview](https://mosquitto.org/man/mqtt-7.html)

<a name="mosquitto">

## Mosquitto

MQTT Broker. 

I had issues installing via home-brew – the install tries to symlink to sbin, which no longer exists by default in macOS. Was able to get it up and running by manually creating `sbin` and starting via launchctl with `$ brew services start mosquitto`