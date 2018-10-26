### Explored So Far
- [OpenCV (Python)](#OpenCV)
- [ESP32](#ESP32)
- [MQTT](#MQTT)
- [Mosquitto](#mosquitto)

<a name="opencv">

## OpenCV
Used Python OpenCV to make basic broom MIDI instrument. Contour detection and min bounding box used to determine hand position on bright blue broom – was a little slow/unresponsive.

__References__

[OpenCV Intro to Contours](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html#contours-getting-started)

<a name="ESP32">

## ESP32
Tested ESP32 as MIDI controller over WiFi via MQTT

<a name="MQTT">

## MQTT

MessageQueue Telemetry Transport (MQTT)

<a name="mosquitto">

## Mosquitto

MQTT Broker. 

I had issues installing via home-brew – the install tries to symlink to sbin, which no longer exists by default in macOS. Was able to get it up and running by manually creating `sbin` and starting via launchctl with `$ brew services start mosquitto`


