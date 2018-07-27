#### `KASModuleHarpoon`

This module will allow the part to act like a grapple/harpoon.

Sample module configuration with the default values :
```
MODULE
{
	name = KASModuleHarpoon
	forceNeeded = 5
	rayDir = (0,-1,0)
	rayLenght = 1
	partBreakForce = 10
	staticBreakForce = 15
	attachToPart = true
	aboveDist = 0
	attachStaticSndPath = KAS/Sounds/grappleAttachStatic
	attachPartSndPath = KAS/Sounds/grappleAttachPart
	attachEvaSndPath = KAS/Sounds/grappleAttachEva
	detachSndPath = KAS/Sounds/grappleDetach
}
```

- `forceNeeded`: Force needed on inpact to attach the grapple
- `rayDir`: Direction of the raycast used to detect the surface of the collided object
- `rayLenght`: Lenght of the raycast used to detect the surface of the collided object
- `partBreakForce`: Force needed to detach the grapple from a part
- `staticBreakForce`: Force needed to detach the grapple from the ground or a static object
- `attachToPart`: Allow or not the grapple to attach to part
- `aboveDist`: Attach distance above the collided object
- `attachStaticSndPath`: Path of the sound used when the grapple is attached to the ground or a static object
- `attachPartSndPath`: Path of the sound used when the grapple is attached to a part
- `attachEvaSndPath`: Path of the sound used when the grapple is attached to a kerbal
- `detachSndPath`: Path of the sound used when the grapple is detached