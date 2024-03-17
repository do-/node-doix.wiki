`Application` is a class which (singleton) instance contain everything necessary to produce and execute unlimited number of similar [Job](Job)s sharing a common library of business methods, some global variables (visible as properties) etc.

# Constructor
Though it is not necessary, the `Application` class is presumed to be inherited from, so its constructor should be called as `super ()`:

```js
const {Application} = require ('doix')

class MyApplication extends Application () {

  constructor (conf) {

    super ({

      globals: {
        conf
      },

      generators: {
        uuid: uuid.v4 () // just an example, no dependency
      },

      pools: {
        db: new DbPoolPg (conf.db)
      },

      modules: { // all ModuleMap options
        dir: {
          root: ['/opt/myProject'], 
//        filter: (str, arr) => arr.at (-1) === 'Content'
//        live: config.debug,
        },
//      ext: '.js',
//      watch: config.debug,
//      merger: new myObjectMerger (someOptions)
      }, 

//    methodSelector: myMethodSelector,

    })

  }

}
```

The only parameter here is a bag of options (see below).

## Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `globals` | `{app: this}` | an object of properties to be injected in each new job as is. For function valued properties, this works like using mixins.
| `generators` | `{}` | an object of functions to calculate properties injected in each new job
| `handlers` | `{}` | a bag of event handlers to be set for each new job
| `pools` | `{}` | an object of [ResourcePool](ResourcePool)s to inject proxies to necessary shared resources in each new job
| `modules` |  | a [ModuleMap](ModuleMap) options object.
| `methodSelector` | `new MethodSelector ()` | a [MethodSelector](MethodSelector) descendant instance
| `logger` | [`ConsoleLogger.DEFAULT`](https://github.com/do-/node-doix/wiki/ConsoleLogger) | A [winston](https://github.com/winstonjs/winston) like Logger object instance to inject by default in each `Job` created
|`trackerClass`| [`JobLifeCycleTracker`](https://github.com/do-/node-doix/wiki/JobLifeCycleTracker) | An [LifeCycleTracker](https://github.com/do-/node-doix/wiki/LifeCycleTracker) descendant class to create for each new `Job` instance|

# Methods
## `createJob (rq = {})`
This synchronous method returns a new [Job](Job) instance bound to this `Application`. The job is not launched automatically. The caller of this method is supposed to do the following with the result obtained:
* set/adjust the `Job`'s properties;
  * including a new `trackerClass` instance set as `job.tracker`
* subscribe handlers to its events;
* explicitly call `job.toComplete ()`;
* optionnally, `await` its result or set then/catch/finally (not necessary with both `end` and `error` handlers properly set).