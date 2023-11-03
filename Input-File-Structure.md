HI-Mach is run through the command line only. When himach.exe is run, the user must give an input file which specifies the geometry, flow conditions, methods, etc. This page describes the structure of the input file and the options available to the user.

## Example input
HI-Mach uses the common JSON file format for input. JSON files have a nested dictionary structure, where information is stored in key-value pairs. A basic HI-Mach input file looks like the following

example_input.json

```json
{
    "flow": {
        "freestream_direction": [ 100.0, 0.0, -10.0 ],
        "mach_number" : 6.5,
        "gamma" : 1.4

    },
    "geometry": {
        "file": "my_swept_wing.vtk",
        "reference": {
            "area": 1.0
        }
    },
    "solver": {
        "windward_method" : "modified-newtonian",
        "leeward_method" : "prandtl-meyer",
    },
    "output": {
        "body_file": "swept_wing_result.vtk",
        "report_file": "report.json"
    }
}
```

## Input Specification
As shown above, HI-Mach input files have four main parts: flow, geometry, solver, and output. We will describe each of these and the options available in turn.

For nested settings (such as ```"reference"``` under ```"geometry"```), if a parent is not specified, then all its children will adopt the default values. All settings which have no default must be specified.

### Flow
The flow section describes the freestream flow into which the mesh is inserted. It is structured as follows:

```json
{
    "flow" : {
        "freestream_velocity" : [<X VELOCITY>, <Y VELOCITY>, <Z VELOCITY>],
        "mach_number" : <MACH>,
        "gamma" : <GAMMA>
    },
...
}
```

The available options for each of these parameters are as follows:

| Key | Value Type | Required or Optional | Allowable Values | Default Value | Description |
| --- | ---------- | -------------------- | ---------------- | ------------- | ----------- |
| freestream_velocity | list of floats | required | arbitrary | N/A | Oncoming freestream velocity direction expressed in the mesh (global) coordinate system. The magnitude of the vector has no effect on the solution. |
| gamma | float | optional | arbitrary | 1.4 | Freestream ratio of specific heats. |
| mach_number | float | required | greater than 1.0 | N/A | Freestream Mach number. |