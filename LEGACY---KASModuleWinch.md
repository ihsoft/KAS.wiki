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