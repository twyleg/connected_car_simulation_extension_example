# Simple Client

This example connects to the simulation over WebSocket, reads the current vehicle input, and sends back vehicle output commands.

## Setup

Create and activate a virtual environment from the repository root:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the Python dependencies for the example:

```bash
pip install -r requirements.txt
```

## Run The Simulation

You can start either the generic simulation from the installed package or the custom simulation extension from this repository.

### Option 1: Run The Generic Package Simulation

Start the built-in simulation in one terminal:

```bash
source venv/bin/activate
connected_car_simulation
```

Use this when you want to run the default simulation provided by the package without loading the custom example model from this repository.

### Option 2: Run The Custom Simulation Extension

Start the extended simulation in a new terminal:

```bash
cd ../simulation_extension/
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

python example_simulation_extension.py
```

Use this when you want to run the simulation together with the custom `ExampleModel` defined in `examples/python/simulation_extension`.

The simple client connects to `ws://localhost:8081`, so keep either simulation running before starting the client.

## Start The Example Client

Open a second terminal and start the client:

```bash
source venv/bin/activate
python example_client.py
```

The client polls vehicle input from the simulation and sends simple acceleration and target velocity commands back to it.
