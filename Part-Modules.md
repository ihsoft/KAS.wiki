The KAS plugin exposes part modules (classes extending the KSP `PartModule` class) which can be used by other mods. The license details exactly which modules are allowed for use.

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

#### `KASModulePartBay`

This module will allow a part using the module `KASModuleGrab` to be mounted in. 

Sample module configuration (exemple) :
```
MODULE
{
	name = KASModulePartBay
	BAY
	{
		attachNode = top
		type = containerA
        	        type = containerB
	}
	BAY
	{
		attachNode = bottom
		type = containerC
	}
}
```

- `BAY`: This node can be added several times if needed, each "BAY" add a slot for mounting a part
- `attachNode`: Name of the attach node used to determine the slot position and rotation
- `type`: Determine the type of part allowed, related to the bayType value set in the `KASModuleGrab`. Can be added several times to allow multiple parts.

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

#### `KASModuleWinch`

This module will make the part act like a winch.

Sample module configuration with the default values :
```
MODULE
{
name = KASModuleWinch
maxLenght = 50
cableSpring = 1000
cableDamper = 0.1
cableWidth = 0.04
motorMaxSpeed = 1
motorMinSpeed = 0.01
motorAcceleration = 0.01
powerDrain = 0.5
releaseOffset = 1
headTransformName = head
headMass = 0.01
headPortNodeName = portNode
connectedPortNodeName = bottom
anchorNodeName = anchorNode
evaGrabHeadPos = (0.05, 0.01, -0.11)
evaGrabHeadDir = (0,0,-1)
evaDropHeadPos = (0.05, 0.01, -0.16)
evaDropHeadRot = (180.0, 0.0, 0.0)
ejectEnabled = true
ejectForce = 20
lockMinDist = 0.08
lockMinFwdDot = 0.90
}
```

- `maxLenght`: Max lenght of the cable
- `cableSpring`: Spring force used to keep the winch mount and the hook together
- `cableDamper`: Damper force used to dampen the spring force
- `cableWidth`: Width of the cable.
- `motorMaxSpeed`: Max speed of the winch on extend/retract
- `motorMinSpeed`: Min speed of the winch on extend/retract
- `motorAcceleration`:  Acceleration of the winch motor
- `powerDrain`: Power consumption when the winch is used
- `releaseOffset`: Cable max lenght added to the physic spring joint on release. 
- `headTransformName`: Name of the cable head transform in the model (the connector).
- `headMass`: Mass of the head/connector transform. Cannot exceed the winch mass otherwise it will be ignored
- `headPortNodeName`: Name of the node gameobject used to determine the position/rotation of the head plugged (this gameobject must be child of the head transform)
- `connectedPortNodeName`: Name of the attach node where the connector port / hook will be attached.
- `anchorNodeName`: Name of the node gameobject used to determine where the cable start
- `evaGrabHeadPos`: Head position on the kerbal EVA when grabbed
- `evaGrabHeadDir`: Head direction on the kerbal EVA when grabbed
- `evaDropHeadPos`: Head position on the kerbal EVA on drop
- `evaDropHeadRot`: Head rotation on the kerbal EVA on drop
- `ejectEnabled`: Enable/disable the eject feature
- `ejectForce`: Ejection force of the connector (apply only when ejectEnabled = true)
- `lockMinDist`: Minimum connector distance needed for lock (not used with a hook or if the connector is not plugged)
- `lockMinFwdDot`: Minimum connector alignement needed for lock (1 is perfectly aligned, not used with a hook or if the connector is not plugged)