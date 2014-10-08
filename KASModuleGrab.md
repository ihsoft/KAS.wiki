The KAS plugin exposes part modules (classes extending the KSP `PartModule` class) which can be used by other mods.

#### `KASModuleGrab`

This module will add the possibility to grab, attach, store and mount a part from Eva. 

Sample module configuration with the default values :
```
MODULE
{
name = KASModuleGrab			
evaTransformName = jetpackCollider
evaPartPos = (0.0, 0.0, 0.0)		
evaPartDir = (0,0,-1)
attachNodeName = null
customGroundPos = false
dropPartPos = (0.0, 0.0, 0.0)		
dropPartRot = (0.0, 0.0, 0.0)
physicJoint = false	
addPartMass = true
storable = false
stateless = true
storedSize = 1
bayType = null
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

- `evaTransformName`: Name of the transform used for attaching the part to EVA. Can be "jetpackCollider" or "helmetCollider", 
- `evaPartPos`: Position of the grabbed part relative to the transform.
- `evaPartDir`: Direction of the grabbed part. Specified relative to the transform as the normal of an imaginary surface the part is surface-attached to.
   * Tuning the position and direction can require a lot of trial and error, so KAS provides an in-game debug GUI for doing that. To activate, press `Ctrl-K` in flight, then `Ctrl-click` the part you are testing. The window enables you to tweak the parameters on the fly, and you just need to drop and re-grab the part for them to take effect. To avoid confusion, make sure you are working with only one part at a time.
- `attachNodeName`: Name of the attach node used as reference, if not set the surface node will be used
- `customGroundPos`: If true, dropped part on the ground will move according to dropPartPos and dropPartRot 
- `dropPartPos`: Position when dropped on ground (only if `customGroundPos` = true)
- `dropPartRot`: Rotation in degree when dropped on ground (only if `customGroundPos` = true)
- `physicJoint`: If true, a physic joint will be used on grab between eva and part. Be aware that the control of the eva may be much more difficult if not impossible. (especially using eva RCS)
- `addPartMass`: If true, part mass will be added to the kerbal eva on grab (only if `physicJoint` = false)
- `storable`: If true, the part can be stored in a container using the module `KASModuleContainer`
- `stateless`: If true (default), the container stores just a counter for parts of this type. Otherwise, when you store a used part from EVA it will save the whole state. Since this bloats the persistence file, only use false for parts that need it, like resource containers, single use parts or similar.
- `storedSize`: Size of the part in the container
- `bayType`: Allow part to be mounted on another part using the module `KASModulePartBay`, type name must be the same
- `bayNode`: Attach node used on the part for mounting it in another part using the module `KASModulePartBay`
- `bayRot`: Rotation of the part mounted
- `attachMaxDist`: Max attach distance from kerbal eva
- `attachOnPart`: Allow part to be attached on another part
- `attachOnEva`: Allow part to be attached on kerbal eva
- `attachOnStatic`: Allow part to be attached on a static object (buildings, ground, etc...)
- `attachSendMsgOnly`: If true, only a message will be send to others module on attach.
- `grabSndPath`: File path of the sound file used when the part is Grabbed
- `attachPartSndPath`: File path of the sound file used when the part is attached to another one
- `attachStaticSndPath`: File path of the sound file used when the part is static attached
- `detachSndPath`: File path of the sound file used when the part is detached 
