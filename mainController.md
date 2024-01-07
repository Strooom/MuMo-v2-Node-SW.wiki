the **mainController** class is the orchestra conductor who makes all subsystems play together in a deterministic way. 

Why do we need it ? Without it, you will run into a number of race conditions, which at some time will render the device in a corrupt state/context:
* LoRaWAN transmission taking place before all networking settings are set or updated as a whole
* Settings being changed from the CLI and from the LoRaWAN downlink at the same time
* New measurements being started where some previous measurements are still ongoing

The mainController consists of a stateMachine, with a number of states (mainState) which are normally cycled through sequentially.
All external / asynchronous events are channeled to the mainController via a eventBuffer FIFO

The most important member functions are:
* `initialize()`
* `handleEvents()`