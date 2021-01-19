# Architecture
Here is how the application is splitted in components and how they are interacting.

## General workflow
1. The user code its application using its preferred IDE. 
2. The user modelize the world connected to its board using the a modelisation tool (Catia, Dymola, Mathlab/Simulink, OpenModelica) and export it as FMU Co-Simulation Standalone.
3. The user logs in Raspnloop website, opens or creates a new project
4. The user selects the board to emulate.
5. The user upload the FMU and configure the connection to the board and the measure probe 
6. The user starts the board
7. When the board is started, user is invited to connect via SSH.
8. User dowload is application on the emulated board and run it providing the rigthLD_PRELOAD ENV variable.
9. Simulation start with the application.
10. During all the simulation, data are exchanged between the emlated board (that executes the user's code) and the server (that runs the simulation)
11. The simulation ends when the user's code stop, or when the configured simulation time is over.
12. Signal probed during simulation are visible on the website.

## Components

[[https://github.com/RaspInLoop/ria-devdoc/raw/master/pictures/Architecture%20high%20level.png]]

### Emulator

### Model Editor
Used to modelize the "world" connected to the user's board. This rich internet application allows to select existing model in a prefilled library and connect them together and to the board. Model are then saved via a [Storage](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Storage) service, to be used by the simulation.
### Simulation Control & Result
Under this name, we have an web application and a web service. WebService is used by [plugins](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-IDE-Plugins) to get the list of existing model to start and control the [co-simulation](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Co-Simulation-Tool).
Web Application report the simulation status and display result graphs if any.
Both connect to [Storage](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Storage) service to get models and store simulation results.
### Simulator
Receiving a model and an FMU ([FMI](https://fmi-standard.org/) Unit) from Simulation Control & Result, the co-simulation tool is run in an isolated environment. Simulation data are exchanged with the plugin while [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) receive the status and some data for graph (if any)
### Storage
Models, configuration of simulation, results, etc are persisted in DB. This(those) service(s) is responsible to store and retrieve information.  [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) and [Model Editor](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Model-Editor) are the main collaborators.
### Administration Console
In order to manage, check, supervise the application, Adminitration Console gives to RaspInLoop administrators a way 
* To query the Model DB. 
* To see the list of running simulation
* To manage account/user 
* ...