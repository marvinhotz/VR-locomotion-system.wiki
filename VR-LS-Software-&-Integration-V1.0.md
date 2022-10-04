The Software is currently in early development, yes it is running stable, but:
* Made for ESP8266 not ESP32 (Not so hard to change)
* Not cleanly structured
* Not suitable for a community project (yet)
* The Code is just dumped on here, so mostly your concern how to get it to work
* I am currently working / studying over 100% 
* Written by Marvin


While programming, I considered possible ways for hardware integration.
* System emulates a mouse or joystick. These inputs are interpreted and implemented by a game engine as movement inputs. Using mouse inputs in the form of deltas for movement allows very precise movements, but is only supported if you write a VR game yourself. (Unreal Engine or Unity)
Joystick inputs are also usually not interpreted correctly by games and also have a poor resolution. (Current solution)
* The movements are currently sent serial from one microcontroller to the next. This means that they can be directly interpreted by the PC, but this does not work with common VR games. I have written an Unreal Engine demo for the proof of concept that can interpret such inputs. (It only managed to run @20Hz, ups, the reason i switched to mouse deltas) The best thing would be to write a special driver intended for the system, something like the OpenGloves driver, which also supports serial inputs.


That means for proper function a special VR driver must be written. (I personally don't like to fight with API's)

The code flow can be found in a PDF named like that, there are also the Pinouts.

## Conclusion (Disclaimer)
The system is currently difficult to integrate, so the project is only recommended for developers who can code. (for now)
For developers who like to make VR games in Unreal, the system is well suited and can be easily integrated with the following code. (Add to level Blueprint)

<img width="1073" alt="Input Unreal" src="https://user-images.githubusercontent.com/22561089/193836134-27ba21dd-2ebf-445d-93a5-97d686e93dc6.png">
