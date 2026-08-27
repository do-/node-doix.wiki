`Application` is a container class that combines a registry of [`modules`](https://github.com/do-/node-require-sliced/wiki/ModuleMap) with [`namingConventions`](NamingConventions) and resource [`pools`](ResourcePool)s necessary for executing business methods.

The purpose of `Application` is to host [`JobSource`](https://github.com/do-/node-doix/wiki/JobSource)s that produce [`Job`](https://github.com/do-/node-doix/wiki/Job)s to execute business methods: either for incoming requests or based on internal schedules.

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
| `globals` | see _Default globals_ below | an object of properties to be injected in each new job as is. For function valued properties, this works like using mixins.
| `generators` | `{}` | an object of functions to calculate properties injected in each new job
| `handlers` | `{}` | a bag of event handlers to be set for each new job
| `pools` | `{}` | an object of [ResourcePool](ResourcePool)s to inject proxies to necessary shared resources in each new job
| `modules` |  | a [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap) options object.
| `namingConventions` | `new NamingConventions ()` | a [NamingConventions](NamingConventions) descendant instance
| `logger` | | A [winston](https://github.com/winstonjs/winston) Logger
| `jobClass` | `Job` | Default `jobClass` value for all [`JobSource`](https://github.com/do-/node-doix/wiki/JobSource)s in this application

### Default `globals`
```js
app: this,
[Tracker.LOGGING_EVENTS]: {
  method: {
    level: 'info',
      message: s => s,
      details: function () {return this.request},
    },		
    finish: {
      level: 'info',
      message: s => s,
      elapsed: true,
    }
}
```

## Properties
| Name | Default value
| ------------- | ------------- 
| `defaultJobSource` | The first `JobSource` created with the reference to this application instance
| `jobSources` | The Map of all `JobSource`s registered with tis Application, indexed by `name`

# Methods

## Public

### `exec (request = {}, options = {})`
This asynchronous method creates a [`Job`](https://github.com/do-/node-doix/wiki/Job) instance, awaits its [outcome](https://github.com/do-/node-doix/wiki/Job#outcome-) and returns the value obtained or rethrows the error occured. Shortcut to [`defaultJobSource.exec`](https://github.com/do-/node-doix/wiki/JobSource#exec-request---options--).

### `spawn (request = {}, options = {})`
This synchronous method creates a [`Job`](https://github.com/do-/node-doix/wiki/Job) instance, launches its workflow and exits immediately. Shortcut to [`defaultJobSource.spawn`](https://github.com/do-/node-doix/wiki/JobSource#spawn-request---options--).

## Internal

### `getMethod (request)`
Uses `namingConventions` to derive `moduleName` and `methodName` from the given `request`, then calls [modules.getMethod (moduleName, methodName)](https://github.com/do-/node-require-sliced/wiki/ModuleMap#getmethod-modulename-methodname)