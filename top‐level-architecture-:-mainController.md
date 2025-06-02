the **mainController** class is the orchestra conductor who makes all subsystems play together in a deterministic way. 

Why do we need it ? For the sake of maintainability, the subsystems are independent modules, with no dependencies to other subsystems. 
Example, the 'cli' subsystem does not know about the 'power' subsystem, which knows if USB is connected or not.
So the mainController will coordinate by asking the power subsystem if USB is connected, and if so by instructing the cli to check for incoming commands. But it will only do this when no LoRaWAN transmission is active, in order to not disturb the strict timings of this module.

The mainController consists of a **stateMachine**, with a number of states (mainState) which are normally cycled through sequentially.

All asynchronous events are events are channeled to the mainController via an eventBuffer FIFO, to achieve thread-safety between interrupt handlers and the main application.

The most important member functions are:
* `initialize()` : initialize the application, and all subsystems
* `run()` : main thread of the application, runs forever