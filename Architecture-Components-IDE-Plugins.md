# IDE Plugins

## Status of Development
**Not Started**
## Overview
IDE Plugins are the code called by the user when he wants to start its debug session.
This code will:
* communicate with the [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) webservice to receive a list of designed model
* start the simulation via the [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result) webservice.
* intercept internal calls to control IOs of the board, in order to give them when asked by the [co-simulation](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Co-Simulation-Tool).
* receive simulated IO's values from the [co-simulation](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Co-Simulation-Tool).
## Specifications
**Not yet specified.**

We need common specification regarding the communication with:
* [Simulation Control & Result](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Simulation-Control-&-Result)
* [co-simulation](https://github.com/RaspInLoop/ria-devdoc/wiki/Architecture-Components-Co-Simulation-Tool)

We need also to list supported IDE
* Intellij Idea
* Eclipse
* Visual Studio Code

And in addition we have to list supported IO library
* [Pi4J](https://pi4j.com/1.2/index.html)
* [Eclipse Mraa](https://github.com/eclipse/mraa) ([java binding](http://iotdk.intel.com/docs/master/mraa/java/))
* [Eclipse Mraa](https://github.com/eclipse/mraa) ([python binding](http://iotdk.intel.com/docs/master/mraa/python/))
* [Eclipse Mraa](https://github.com/eclipse/mraa) ([node.js binding](http://iotdk.intel.com/docs/master/mraa/node/))
## Implementation
**Nothing**
## Further Idea
First version of RaspInLoop could be very inspiring because it already does some part of the specifications( A least for eclipse supporting Pi4J Library
