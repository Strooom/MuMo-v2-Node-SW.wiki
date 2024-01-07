To encapsulate functionality, I mostly use a C++ class, eg. `logging`, `display`, `battery`.

For many of these subsystems/components there should only be one instance. In those cases, I use fully static classes, ie. all members are static and the class contructor has `= delete;` which prevents creation of instances.

All members and member functions can simply be called using the class scope operator, eg:
* `logging::snprintf("error");`
* `display::goSleep();`