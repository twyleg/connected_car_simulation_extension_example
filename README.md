# Connected Car Simulation Extension Examples

This repository contains small example projects for extending and interacting with [`connected_car_simulation`](https://github.com/twyleg/connected_car_simulation).

The simulation package itself is maintained separately. For details about the simulation, its built-in models, configuration, and package-level usage, refer to:

- https://github.com/twyleg/connected_car_simulation

## Repository Contents

This repository currently contains Python and MATLAB example projects:

### Python

- [examples/python/simple_client/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/python/simple_client/README.md)
  Shows how to create a Python client that connects to the simulation over WebSocket, reads vehicle input, and sends vehicle output commands.
- [examples/python/simulation_extension/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/python/simulation_extension/README.md)
  Shows how to create and register a custom simulation model and run an extended simulation instance.

### MATLAB

- [examples/matlab/simple_client/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/README.md)
  Shows how to control the simulation from MATLAB using the HTTP action API.

## Examples

### Python

#### Simple Client

The simple client example demonstrates how to:

- create a Python virtual environment
- install dependencies with `pip`
- run either the generic package simulation or the custom extension example
- connect to the simulation at `ws://localhost:8081`
- poll vehicle input and send control commands back to the simulation

Start here:

- [examples/python/simple_client/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/python/simple_client/README.md)

#### Simulation Extension

The simulation extension example demonstrates how to:

- define a custom `SimulationModel`
- create a matching factory
- register the custom model with `ConnectedCarSimulation`
- provide optional HTML, CSS, and JavaScript resources for the UI
- load custom model instances from XML configuration

Start here:

- [examples/python/simulation_extension/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/python/simulation_extension/README.md)

### MATLAB

#### Simple Client

The MATLAB simple client example demonstrates how to:

- call the simulation HTTP API from MATLAB
- fetch vehicle input data
- send vehicle output commands
- run a simple closed-loop controller from MATLAB

Start here:

- [examples/matlab/simple_client/README.md](/home/twyleg/dev/workspace/connected_car_simulation_extension_example/examples/matlab/simple_client/README.md)
