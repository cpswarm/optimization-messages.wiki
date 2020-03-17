This project provides a serial of APIs used for the interaction of three main components ([Simulation and Optimization Orchestrator](https://github.com/cpswarm/SimulationOrchestrator), [Optimization Tool](https://github.com/cpswarm/frevo-next) and [Simulation Manager](https://github.com/cpswarm/StageSimulationManager)) based on parameter optimization in the distributed architecture of the Simulation and Optimization Environment in the [CPSWarm](https://github.com/cpswarm) project. 

All of these APIs are used to transfer messages between the components by integrating an XMPP client to connect with each other through the XMPP server to control the optimization progress, automatically publish their own presence status and backup the optimization status for optimization recovery. They can be divided into three main groups based on their functionalities.

| Tables   |          Are         |              Cool |
|----------|:--------------------:|------------------:|
| col 1 is | left-aligned c c c c | * $1600 * cdjc * csc aa |
***

| col 2 is |       centered       |               $12 |
| col 3 is |     right-aligned    |                $1 |
***

| API                    | Description                                                                                                                                              | Components involved                                                                                                                                   | Type of communication | Data included                                                                                                                                                                                                                                                                                                                                                  |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OptimizationStatusType | Emulation of the possible status of the optimization process. It’s a field of the OptimizationStatus API, but also a field of OptimizationTaskStatus API | Sent by a OT to the SOO through the OptimizationStatus message, or published by OT through its available presence when optimization status is changed | Text message.         | Emulation: 
<ul><li>None: unknown optimization process.<\li> 
<li>Started: Optimization is started, reply to the StartOptimization message<\li>
<li>Running: Optimization is running.<\li>
<li>ErrorOptimizationFaild: Optimization is failed in OT side due to unknown error<\li>
<li>Cancelled: Optimization is cancelled by request from SOO<\li> 
<li>Complete: Optimization is completed successfully<\li><\ul> |
|                        |                                                                                                                                                          |                                                                                                                                                       |                       |                                                                                                                                                                                                                                                                                                                                                                |
|                        |                                                                                                                                                          |                                                                                                                                                       |                       |                                                                                                                                                                                                                                                                                                                                                                |

1. **eu.cpswarm.optimization.messages**
   ![parameter optimization API1](https://user-images.githubusercontent.com/28948513/76872291-88da8380-686c-11ea-89b6-fb86a41b2739.jpg)
1. **eu.cpswarm.optimization.statuses**
   ![parameter optimization API2](https://user-images.githubusercontent.com/28948513/76885988-694d5600-6880-11ea-9a80-f5a0c2e65c5a.jpg)
1. **eu.cpswarm.optimization.parameters**