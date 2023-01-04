`JobEventLogger` is an [`EventLogger`](EventLogger) descendant for tracking and logging [`Job`](Job)'s lifecycle.

# Constructor
The only parameter is the [`Job`](Job) to be observed. Presumed to be used in [`Application`](Application)'s `generators` list:

```js
//new Application ({...
  generators: {			
    eventLogger: job => new JobEventLogger (job),
    //...
  },
//...}
```
