#### `KASModulePort`

This module will allow the part to be used as a connector port for winches.

Sample module configuration with the default values :
```
MODULE
{
	name = KASModulePort
	attachNode = top
	breakForce = 30
	nodeType = kasplug
	rotateForce = 1
	plugSndPath = KAS/Sounds/plug
	unplugSndPath = KAS/Sounds/unplug
	plugDockedSndPath = KAS/Sounds/plugdocked
	unplugDockedSndPath = KAS/Sounds/unplugdocked
}
```

- `attachNode`: Name of the attach node used to determine the position and orientation of the connector 
- `breakForce`: Force needed to break the physic joint of the connector
- `nodeType`: 
- `rotateForce`: Rotational force applied when rotating the port to the left or right
- `plugSndPath`: Path of the sound used on plug (undocked)
- `unplugSndPath`: Path of the sound used on unplug (undocked)
- `plugDockedSndPath`: Path of the sound used on plug (docked)
- `unplugDockedSndPath`: Path of the sound used on unplug (docked)