The Purpose of Logging
Logging is an important function of any software and for Vpon, benefits the following groups of people in the manners described:

* The service administrator — provides detailed information that lets them know if the service is running correctly
* Operation / Devop — provides details and evidence of possible problems to help resolve incidents and issues
* Developers — allows them to trace code execution without attaching a debugger

When you write any code, you should ask yourself what you would want to see, from the point of view of the above three people. If you were running a server, what would you want to be notified of? If you were handling a support case regarding some problem with the system, what information would you need? If you were tracing a bug in the code, what would you want to see logged?

## Log Levels
### ERROR
This level serves as the general error facility. It should be used whenever the software encounters an unexpected error which preventsfurther processing. The reporting component may attempt recovery which may affect system availability or performance for a period of time, or it may forcefully terminate if it is unable to recover. This level is always reported for all software components.

There are three examples when this level should be used:

* Incorrectable internal state inconsistency, such as when a JVM reports an OutOfMemoryError. The toplevel handler would log this condition and force an JVM exit, as it is not capable of continuing execution.
* Internal state inconsistency, which is correctable by flushing and re-creating the state. In this case the component would log an event, which would indicate what assertion has been violated and that the state has been flushed to recover.
* Request-level processing error, e.g. the application encounters an error which is preventing a particular request from completing, but there is no indication of systematic failure which would prevent other requests from being successfully processed.
The primary audience are monitoring systems and system operators, as the events reported have impact on operational performance of the system.
***

## Resources
[Vpon Logging Best Practice ](https://github.com/vpon/logging-best-practice)
