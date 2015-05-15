#### `KASModuleMagnet`

This module will allow the part to act like a magnet.

Sample module configuration with the default values :
```
MODULE
{
	name = KASModuleMagnet
	powerDrain = 1
	breakForce = 10
	minFwdDot = 0.998
	minRollDot = 0
	attachToEva = false
	attachSndPath = KAS/Sounds/magnetAttach
	detachSndPath = KAS/Sounds/magnetDetach
	magnetSndPath = KAS/Sounds/magnet
	magnetStartSndPath = KAS/Sounds/magnetstart
	magnetStopSndPath = KAS/Sounds/magnetstop
}
```

- `powerDrain`: Power drained when magnet is activated
- `breakForce`: Force needed to break magnet attachement
- `minFwdDot`: 
- `minRollDot`: 
- `attachToEva`: Set if the magnet can grab kerbal or not
- `attachSndPath`: Path of the sound used when a part is attached to the magnet
- `detachSndPath`: Path of the sound used when a part is detached from the magnet
- `magnetSndPath`: Path of the sound used when the magnet is running (loop)
- `magnetStartSndPath`: Path of the sound used when the magnet is started
- `magnetStopSndPath`: Path of the sound used when the magnet is stopped