This project provides a serial of APIs used for the interaction of three main components ([Simulation and Optimization Orchestrator](https://github.com/cpswarm/SimulationOrchestrator), [Optimization Tool](https://github.com/cpswarm/frevo-next) and [Simulation Manager](https://github.com/cpswarm/StageSimulationManager)) based on parameter optimization in the distributed architecture of the Simulation and Optimization Environment in the [CPSWarm](https://github.com/cpswarm) project. 

All of these APIs are used to transfer messages between the components by integrating an XMPP client to connect with each other through the XMPP server to control the optimization progress, automatically publish their own presence status and backup the optimization status for optimization recovery. They can be divided into three main groups based on their functionalities.

API
Description
Components involved
Type of communication
Data included
ParameterDefinition

The definition of the parameters which include the key information used in the simulation run to control the result. These parameters are to be optimized in an optimization. OT will generate the parameter values based on the definition
Sent from a SOO to OT through the optimization configuration message integrated in the StartOptimization message
Text message.

Emulation:
•	name: the name of the parameter.
•	meta: the meta information of the parameter
•	minimum: the minimum value of the parameter
•	maximum: the maximum value of the parameter
•	scale: the number to increase by when scale for each time

| Tables   |      Are      |  Cool |
|----------|:-------------:|------:|
| col 1 is |  left-aligned | * $1600 |
| col 2 is |    centered   |   $12 |
| col 3 is | right-aligned |    $1 |

1. **eu.cpswarm.optimization.messages**
   ![parameter optimization API1](https://user-images.githubusercontent.com/28948513/76872291-88da8380-686c-11ea-89b6-fb86a41b2739.jpg)
1. **eu.cpswarm.optimization.statuses**
   ![parameter optimization API2](https://user-images.githubusercontent.com/28948513/76885988-694d5600-6880-11ea-9a80-f5a0c2e65c5a.jpg)
1. **eu.cpswarm.optimization.parameters**