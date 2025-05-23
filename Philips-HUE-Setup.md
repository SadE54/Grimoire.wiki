
In this page we'll see how to setup the toml config file to allow connection between Grimoire and Philips Hue System

The configuration part for Hue is structured like that : 

```toml
[hue]
enabled = false
bridge_ip = "ip.ip.ip.ip"
api_token = "your_hue_api_token"
room = "room_name"
lights = ["id_1", "id_2"]
color = "FF0000"
brightness = 100
effect = "fire"
```

## Enabled
Allow to enable or disabled the use of Hue system. This way you can have a configuration set but not activated. 

## Bridge IP
You need to provide the ip address of your Hue bridge. You can find it using the HUE app in the settings of your bridge or in your router settings.
> [!IMPORTANT]
> A Hue Bridge is mandatory to be able to drive the Hue lights

## Hue Api Token
This is currently a little tricky , you have to follow this guide : https://developers.meethue.com/develop/get-started-2/
Basically, you have to push the Hue Bridge button , then sending a specific request to the Hue bridge using the embedded debug tool.

> [!NOTE]
> An Grimoire command will be added soon to gather the Hue token easily

Then just copy past it in `api_token` key

## Room
Here you can provide a room name as defined in your already existing Hue system . It's not possible to set up a room directly from Grimoire. 
If you want to drive several lights at the same time , it's easier using room.

## Lights
Here you can provide a list of lights id you want to drive. To get Ids from your system you can follow https://developers.meethue.com/develop/get-started-2/
> [!NOTE]
> An Grimoire command will be added soon to gather the Hue lights Ids easily

## Color
Defines the RGB color used when lights are on.
> [!IMPORTANT]
> This settings can be overridden by the `effect` key.

## Brightness
The brightness used when lights are ON. From 0-100

## Effect
the effect name as defined by Philips Hue. 
The `fire` effect is the coolest one to emulate a torch in game !
> [!IMPORTANT] 
> Not all effect can be applied to all lights. It's hardware and software dependent. Just try !







