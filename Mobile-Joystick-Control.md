### controlling the ROV from a mobile joystick

First, you need to connect to landrov wifi using your mobile phone. The password is written on the ROV router (Small yellow box).

open your browser on your phone and type:
```
192.168.8.106:8080
```

This is the landrov internal web server. 

Next, click on joystick control link.

**The joystick control takes priority over other running control scripts this way you can stop the ROV in case of a bug or unwanted behavior. The overrides last 10 seconds enough to turn off the ROV.**