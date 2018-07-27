#### `KASModuleStrut`

This module allow the part to be used as a start/end point for building pipes or struts.

Sample module configuration with the default values :
```
MODULE
{
	name = KASModuleStrut
	nodeTransform = strutNode			
	type = default
	maxLenght = 4
	maxAngle = 0.10
	breakForce = 15
	allowDock = false
	allowPumpFuel = false
	hasCollider = false
	tubeScale = 0.15
	jointScale = 0.15
	tubeSrcType = Joined
	tubeTgtType = Joined
	hasCollider = false
	textureTiling = 4
	evaStrutPos = (0, 0.03, -0.24)
	evaStrutRot = (270, 0, 0)
	tubeTexPath = KAS/Textures/strut
	sndLinkPath = KAS/Sounds/strutBuild
	sndUnlinkPath = KAS/Sounds/strutRemove
	sndBrokePath = KAS/Sounds/broke
}
```

- `nodeTransform`: Name of the transform used as start/end point for linking
- `type`: Name of the link type. Used as a check to determine if the part linked is compatible (Must be the same name for both parts)
- `maxLenght`: Max lenght of the link
- `maxAngle`: Max angle of the link
- `breakForce`: Force needed to break the link
- `allowDock`: Allow linking two different vessels or not.
- `allowPumpFuel`: 
- `tubeScale`: Scale of the tube generated between both parts
- `jointScale`: Scale of the sphere generated to simulate the tube elbow at start/end point
- `tubeSrcType`: Can be None, Rounded, ShiftedAndRounded or Joined.  
None : Don't create a sphere to simulate tube ending  
Rounded : Create a sphere to simulate tube ending  
ShiftedAndRounded : Create a sphere to simulate tube ending and shift his position related to the size of the tube   
Joined : Create a sphere to simulate tube ending, shift his position related to the size of the tube and create a short tube to the current part   
- `tubeTgtType`: Same as previous parameter but for the target part
- `textureTiling`: Tilling of the texture used for the tube
- `evaStrutPos`: Position of the tube ending on kerbal during link mode
- `evaStrutRot`: Rotation of the tube ending on kerbal during link mode
- `tubeTexPath`: Path of the texture used for the tube
- `sndLinkPath`: Path of the sound used on link
- `sndUnlinkPath`: Path of the sound used on unlink
- `sndBrokePath`: Path of the sound used when the link is broken