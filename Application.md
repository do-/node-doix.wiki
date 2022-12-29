`Application` is a class which (singleton) instance contain everything necessary to produce and execute unlimited number of similar [Job](Job)s sharing a common library of business methods.

# Constructor
Though it is not necessary, the `Application` class is presumed to be inherited from, so its constructor should be called as `super ()`:

```js
const {Application} = require ('doix')

class MyApplication extends Application () {

  constructor (config) {

    super ({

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
| `modules` |  | a [ModuleMap](ModuleMap) options object.
| `methodSelector` | `new MethodSelector ()` | a [MethodSelector](MethodSelector) descendant instance

# Methods
## `createJob ()`
This synchronous method returns a new [Job](Job) instance bound to this `Application`.