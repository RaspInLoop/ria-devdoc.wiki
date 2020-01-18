Welcome to the Raspinloop Developer wiki!

# Overview
Debugging application that interface IO on  [small single-board computer](https://en.wikipedia.org/wiki/Single-board_computer) is made difficult by the lack of simulation of the "physical" world.
The intention is to provide a coupling between a simulation tools and a running application in an IDE.
## use case
The developer code it application in its favorite IDE and design the world connected to its board (ex: A Raspberry Pi with a stepper motor acting on water valve and a water level connected as analog input. This design has to be done on the Raspinloop Web Application.
Then the developer start the debiggin of its code using a Raspinloop launcher (IDE plugin).
Launcher contact the  Web Application and they start the simulation. Output data written by code are sent to the web application, while simulated data are returned to the application as value for their input.

# Why ria
The first version of Raspinloop consisted of a plugin (for Eclipse) and a library (FMI). User need to run it own simulation tool, compatible with FMI (2.0), to start a Co-Simulation.
Co-Simulation, means simulate the model designed within the tool and interact with the FMI module as a submodel.
FMI module (called FMU) is built by Raspinloop plugin. It exchange data with the simulation tool. Those data are generated or used by the java code under debugging.

[[https://github.com/RaspInLoop/ria-devdoc/raw/master/pictures/hiw-overview.png]]

The two main pitfalls of this version are:
* The use of a simulation tool which is not free (matlab/simulink, Catia,...) or not fully compatible ( scilab/xcos/ptolemee...)
* A full implementation (with GUI) in several IDE (eclipse/intelliJ,...) is costly to maintain.
So the project is to develop a small web based simulation tool: A `Rich Internet Application` builds as a single page application, allowing user to model the world connected to its board and to run the simulation.

