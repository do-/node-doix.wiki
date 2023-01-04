`ConsoleLogger` is a singleton object mocking the basic functionality of [winston](https://github.com/winstonjs/winston)'s `Logger`.

[`Application`](Application) uses it by default (unless the corresponding `global` or `generator` is provided) to inject `.logger` in each new [`Job`](Job) created.

# Constructor

It has no parameters and, normally, is not to be called, as `ConsoleLogger.DEFAULT` is always available.

# Global variables

`ConsoleLogger.DEFAULT` is set to a `new ConsoleLogger ()` instance on `require` and is then available globally.

# Methods 
## `log ({message, level})`

Prints the given log object using the system [console](https://nodejs.org/docs/latest/api/console.html). The format is fixed: only 
* the current timestamp (ISO format with machine's time zone shift as `±HH:MM`), 
* `level` ('info' by default) and 
* `message` 

are printed out.