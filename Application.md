`Application` is the top level class which instance, unique per node process, contains all the elements necessary to completely implement the server's business logic.

# Constructor
Though not necessary, normally, the `Application` class is to be inherited

```js
const {Application} = require ('doix')

const myApplication = new Application ({
    modules: {dir: {root: ['/opt/myProject']}}, // and other ModuleMap options
//  methodSelector: myMethodSelector
})
```

The only parameter here is a bag of options (see below).

## Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `modules` |  | a [ModuleMap](ModuleMap) options object.
| `ext` | `'.js'` | module files extension
