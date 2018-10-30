A single "broom-based" instrument will fulfill the guitar and bass guitar roles. 

_This page will be updated with more specific design details over time_

## Computer Vision
Originally, we explored the idea of using CV for controls. There was a bit of lag between the user moving their hands and the note adjusting. The contour recognition was also jumpy, causing random notes to play.

We may still use CV techniques to provide indirect methods of control. For example, body language or total motion in a frame may impact note velocity, instrument volume, or musical style.

## Onboard Sensors
Now we are planning to put integrate an ESP32 board with sensors to create the instrument. We had success building a simple note-on, note-off proof of concept by using covered foil and the ESP32. The board sent raw capacitive sensor levels to the host machine over MQTT fast enough for notes to be synthesized without any noticeable latency.

We will use multiple capacitive sensors along the length of the broom to determine a user's hand position along the "fretboard." 

![CapBroom](https://github.com/jackosx/CAMP/blob/master/docs/assets/CapBroom.png)

_Our super sophisticated guitar from the future_