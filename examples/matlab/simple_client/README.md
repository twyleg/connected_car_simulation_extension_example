# MATLAB Simple Client

This example shows how to control the simulation from MATLAB using the HTTP action API.

The scripts in this folder call the simulation at `http://localhost:8080` and demonstrate how to:

- read ad-hoc vehicle input with [`get_vehicle_input_adhoc.m`](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/get_vehicle_input_adhoc.m)
- read infrastructure vehicle input with [`get_vehicle_input_infrastructure.m`](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/get_vehicle_input_infrastructure.m)
- send vehicle output commands with [`set_vehicle_output.m`](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/set_vehicle_output.m)
- run a complete polling loop with [`simple_example.m`](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/simple_example.m)

## Run The Simulation

Start the generic simulation from the installed package before running the MATLAB scripts:

```bash
connected_car_simulation
```

For package details and simulation setup, refer to:

- https://github.com/twyleg/connected_car_simulation

## Run The MATLAB Example

Open MATLAB, change into this directory, and run:

```matlab
simple_example
```

`simple_example.m` continuously reads the next traffic light state and sends basic target velocity and acceleration commands back to the simulation.
