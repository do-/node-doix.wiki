`Application` is the top level class which instance, unique per node process, contains all the elements necessary to completely implement the server's business logic.

# Constructor
Though it is not necessary, the `Application` class is presumed to be inherited from, so its constructor should be called as `super ()`:

```js
const {Application} = require ('doix')

class MyApplication extends Application () {

  constructor (config) {

    super ({
      modules: {
        dir: {
          root: ['/opt/myProject'], 
//        filter: (str, arr) => arr.at (-1) === 'Content'
//        live: config.debug,
        },
//      ext: '.js',
//      watch: config.debug,
//      merger: new myObjectMerger (someOptions)

      }, // and other ModuleMap options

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
