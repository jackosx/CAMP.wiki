MicroPython is a subset of Python suitable for running on devices such as the ESP32. It allows us to noodle
around in a REPL, perfect for rapid prototyping and trying out new ideas.

* [Set Up MicroPython on ESP32](https://boneskull.com/micropython-on-esp32-part-1/)
* [MicroPython MQTT](https://boneskull.com/micropython-on-esp32-part-2/)


The MicroPython help message is a great intro:
```
Welcome to MicroPython on the ESP32!

For generic online docs please visit http://docs.micropython.org/

For access to the hardware use the 'machine' module:

import machine
pin12 = machine.Pin(12, machine.Pin.OUT)
pin12.value(1)
pin13 = machine.Pin(13, machine.Pin.IN, machine.Pin.PULL_UP)
print(pin13.value())
i2c = machine.I2C(scl=machine.Pin(21), sda=machine.Pin(22))
i2c.scan()
i2c.writeto(addr, b'1234')
i2c.readfrom(addr, 4)

Basic WiFi configuration:

import network
sta_if = network.WLAN(network.STA_IF); sta_if.active(True)
sta_if.scan()                             # Scan for available access points
sta_if.connect("<AP_name>", "<password>") # Connect to an AP
sta_if.isconnected()                      # Check for successful connection

Control commands:
  CTRL-A        -- on a blank line, enter raw REPL mode
  CTRL-B        -- on a blank line, enter normal REPL mode
  CTRL-C        -- interrupt a running program
  CTRL-D        -- on a blank line, do a soft reset of the board
  CTRL-E        -- on a blank line, enter paste mode

For further help on a specific object, type help(obj)
For a list of available modules, type help('modules')
```

## Useful Commands:

Flashing the board with MicroPython (path may differ depending on your download):

` $esptool.py --chip esp32 -p /dev/tty.SLAB_USBtoUART write_flash -z 0x1000 ~/Downloads/esp32-20180511-v1.9.4.bin`


Entering MicroPython REPL:

`$ screen /dev/tty.SLAB_USBtoUART 115200`

End screen session with `CTRL+a, CTRL+\`

Putting on Python files with `ampy`:

`$ ampy -p /dev/tty.SLAB_USBtoUART put boot.py`
