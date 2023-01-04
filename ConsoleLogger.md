`ConsoleLogger` is a singleton object mocking the basic functionality of [winston](https://github.com/winstonjs/winston)'s `Logger`.

[`Application`](Application) uses it by default (unless the corresponding `global` or `generator` is provided) to inject `.logger` in each new [`Job`](Job) created.

