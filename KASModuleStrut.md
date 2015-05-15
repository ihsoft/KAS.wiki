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
        allowPumpFuel = false;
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
- `type`: Name of the link type. Used as a check to determine if the part linked is compatible. Must be the same name for both parts.
- `maxLenght`: 
- `maxAngle`: 
- `breakForce`: 
- `allowDock`: 
- `allowPumpFuel`: 
- `hasCollider`: 
- `tubeScale`: 
- `jointScale`: 
- `tubeSrcType`: 
- `tubeTgtType`: 
- `hasCollider`: 
- `textureTiling`: 
- `evaStrutPos`: 
- `evaStrutRot`: 
- `tubeTexPath`: 
- `sndLinkPath`: 
- `sndUnlinkPath`: 
- `sndBrokePath`: 