In this page we'll see how to setup the Toml config file to allow connection between Grimoire and a WLED device.

For information on how to setup a WLED device , please visit the official webpage : 
https://kno.wled.ge/

The configuration part for Hue is structured like that :

```toml
[wled]
enabled = true
uri = "http://ip.ip.ip.ip"
preset = 1
brightness = 255
```

## Enabled
Allow to enable or disable the use of a WLED device. This way you can have a configuration set but not activated.

## Uri
It must be defined as string with `http://` and Ip as numbers (your device is probably on your local network ).

## Preset
Wled is using the concept of presets to store a lot of settings , and be able to restore them at once. In our case , for the torch , you want to create a preset with the `fire 2012` effect, with the default or custom palettes , and then save as a preset.
Each preset has an unique integer Id. That's the one you have to provide here.

## Brightness
Setup the brightness used when the torch in on. From 1 to 255

> [!TIP]
>  You can use the UDP Forwarding wled feature to trigger several Wled devices at the same time  This way you must have to drive one, and the other linked devices will copy the master one state.
  



