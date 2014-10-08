#### `KASModuleContainer`

This module will make the part a container.  

Sample module configuration with the default values :
```
MODULE
{
	name = KASModuleContainer
	maxSize = 40
        maxOpenDistance = 2
        sndStorePath = KAS/Sounds/hookBayStore
        sndOpenPath = KAS/Sounds/containerOpen
        sndClosePath = KAS/Sounds/containerClose
        bipWrongSndPath = KAS/Sounds/bipwrong
}
```

- `maxSize`: Maximum size allowed related to the sum of all stored part size
- `maxOpenDistance`: Maximum distance from container within GUI will remain open 
- `sndStorePath`: File path of the sound file used when a part is stored
- `sndOpenPath`: File path of the sound file used when the container is opened
- `sndClosePath`: File path of the sound file used when the container is closed
- `bipWrongSndPath`: File path of the sound file used when max size reached
