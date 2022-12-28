`Job` is a class of single-use objects created for each execution of a business method (from [Application](Application)'s [ModuleMap](ModuleMap)).

Its name means "jobs" in [Queueing theory](https://en.wikipedia.org/wiki/Queueing_theory), **not** Oracle Database's ~~[periodic](https://docs.oracle.com/cd/E18283_01/server.112/e17120/scheduse002.htm#i1013041) tasks~~.

This class implements the basic workflow used in all `doix` based server applications. It's presumed to never be inherited from, only extended by setting event handlers.

# Properties

# Methods

# Events
