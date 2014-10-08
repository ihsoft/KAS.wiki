The KAS plugin exposes part modules (classes extending the KSP `PartModule` class) which can be used by other mods.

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