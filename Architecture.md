# Architecture
Here is how the application is splitted in components and how they are interacting.

## General workflow
1. The user modelize the world connected to its board using the modelisation tool on RaspInLoop website.
2. The user code its application using its preferred IDE. 
3. The user start a debugging session using the RaspInLoop plugging of its IDE.
4. The plugin connects to the RaspInLoop servers and propose a list of model to the user.
5. The user selects its model and decide to start the simulation/debug
6. The server, use the model in a co-simulation with a FMI module interacting with the IDE plugin
7. During all the simulation, data are exchanged between plugin (that executes the user's code) and the server (that runs the simulation)
8. The simulation ends when the user's code stop, or when the configured simulation time is over.

## Components

[[https://github.com/RaspInLoop/ria-devdoc/raw/master/pictures/Architecture%20high%20level.png]]

### IDE Plugins
Those plugins are registered in IDE as "launcher". Responsible to start run/debug sessions. It communique with the [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) to select the model to use for the simulation, and to start the simulation.
### Model Editor
Used to modelize the "world" connected to the user's board. This rich internet application allows to select existing model in a prefilled library and connect them together and to the board. Model are then saved via a [Storage](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Storage) service, to be used by the simulation.
### Simulation Control & Result
Under this name, we have an web application and a web service. WebService is used by [plugins](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-IDE-Plugins) to get the list of existing model to start and control the [co-simulation](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Co-Simulation-Tool).
Web Application report the simulation status and display result graphs if any.
Both connect to [Storage](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Storage) service to get models and store simulation results.
### Co-Simulation Tool
Receiving a model and an FMU ([FMI](https://fmi-standard.org/) Unit) from Simulation Control & Result, the co-simulation tool is run in an isolated environment. Simulation data are exchanged with the plugin while [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) receive the status and some data for graph (if any)
### Storage
Models, configuration of simulation, results, etc are persisted in DB. This(those) service(s) is responsible to store and retrieve information.  [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) and [Model Editor](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Model-Editor) are the main collaborators.
### Administration Console
In order to manage, check, supervise the application, Adminitration Console gives to RaspInLoop administrators a way 
* To query the Model DB. 
* To see the list of running simulation
* To manage account/user 
* ...