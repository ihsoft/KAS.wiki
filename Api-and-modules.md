## Part Modules

The Kethane plugin exposes part modules (classes extending the KSP `PartModule` class) which can be used by other mods. The license details exactly which modules are allowed for use.

### `KethaneConverter`

The converter module facilitates transforming resources into others. All input resources must be present for conversion to work, and there must be room for all target resources to be produced. The converter respects the `flowMode` defined in KSP `RESOURCE_DEFINITION` nodes. Multiple converter modules may be defined for a single part. Resources do not need to have `KethaneResource` nodes to be used in a converter.

Sample module configuration:

```
MODULE
{
    name = KethaneConverter
    Label = Rocket Fuel
    InputRates
    {
        Kethane = 4
        ElectricCharge = 12
    }
    OutputRatios
    {
        LiquidFuel = 0.36
        Oxidizer = 0.44
    }
    OutputRates
    {
        MonoPropellant = 0.1
    }
}
```

- `Label`: Name for this converter. Defaults to the list of input resources (e.g. `Kethane/ElectricCharge`).
- `InputRates`: List of input resource consumption rates in units per second.
- `OutputRatios`: List of output resource production mass ratios, in terms of the total input mass rate. A ratio of 1 indicates that the same mass will be produced as is consumed. Each value may be higher or lower than 1. Mass is calculated using the `density` defined in the `RESOURCE_DEFINITION` for each resource.
- `OutputRates`: List of output resource production rates in units per second. Use this when you don't want the converter to account for resource density changes or when you need to produce a massless resource. If a resource is specified in both `OutputRates` and `OutputRatios`, the resulting rates are added.

All `KethaneConverter` properties and nodes are optional.

### `KethaneDetector`

The detector module reveals the presence of resource deposits on the scan map and makes a pinging sound to indicate detection. Detectors have configurable power requirement, scan rate, scan range and detectable resources.

Sample module configuration:

```
MODULE
{
    name = KethaneDetector
    DetectingPeriod = 1.5
    DetectingHeight = 250000
    PowerConsumption = 0.8
    Resource
    {
        Name = Kethane
    }
}
```

- `DetectingPeriod`: Number of seconds between scans.
- `DetectingHeight`: Maximum altitude at which the detector operates.
- `PowerConsumption`: Units of `ElectricCharge` consumed per second. If less power is available than required, the detector consumes whatever is available and runs at a proportional rate.
- `Resource` nodes: Specifies the resources which this detector can scan. Multiple `Resource` nodes can be defined, and the detector will scan for them simultaneously. These resources must have `KethaneResource` nodes defined. If no `Resource` node is given, the detector will scan for all known resources.

