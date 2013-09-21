### Part Modules

The KAS plugin exposes part modules (classes extending the KSP `PartModule` class) which can be used by other mods. The license details exactly which modules are allowed for use.

#### `KASModuleGrab`

This module will add the possibility to grab, attach, store and mount a part from Eva. 
It also define if a part is storable in a container using the module `KASModuleContainer` and allow or not the part to be mounted in another part using module `KASModulePartBay`

Sample module configuration with the default values :
```
MODULE
{
name = KASModuleGrab			
evaPartPos = (0.0, 0.0, 0.0)		
evaPartRot = (0.0, 0.0, 0.0)
customGroundPos = false
dropPartPos = (0.0, 0.0, 0.0)		
dropPartRot = (0.0, 0.0, 0.0)	
addPartMass = true
evaTransformName = jetpackCollider
storable = true
storedSize = 1
bayType = nothing
bayNode = top
bayRot  = (0, 0, 0)
attachMaxDist = 2
attachOnPart = false
attachOnEva = false
attachOnStatic = false
attachSendMsgOnly = false
grabSndPath = KAS/Sounds/grab
attachPartSndPath = KAS/Sounds/attach
attachStaticSndPath = KAS/Sounds/grappleAttachStatic
detachSndPath = KAS/Sounds/detach
}
```

- `evaPartPos `: Position of the grabbed part on eva
- `evaPartRot `: Rotation of the grabbed part on eva
- `customGroundPos`: If true, dropped part on the ground will move according to dropPartPos and dropPartRot. 
- `dropPartPos`: Position when dropped on ground
- `dropPartRot`: Rotation when dropped on ground
- `addPartMass`: 
- `evaTransformName`: 
- `storable`:
- `storedSize`: 
- `bayType`:
- `bayNode`: 
- `bayRot`:
- `attachMaxDist`: 
- `attachOnPart`:
- `attachOnEva`:
- `attachOnStatic`:
- `attachSendMsgOnly`:
- `grabSndPath`:
- `attachPartSndPath`:
- `attachStaticSndPath`:
- `detachSndPath`:
