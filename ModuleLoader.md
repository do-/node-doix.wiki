`ModuleLoader` is wrapper around the standard [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/) function, for a fixed set of directories under given roots with a given filter condition, optionally tracking modification times.

# Constructor

```js
const myModuleLoader = new ModuleLoader ({
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Content', // **/Content/*
//    live: false,
  },
// ext: '.js',
// watch: false,
})
```
The only parameter here is a bag of options (see below). For the `dir` option, a [DirList](DirList) instance is created, other ones are stored as is in eponymous properties.

## Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `dir` |  | a [DirList](DirList) options object
| `ext` | `'.js'` | module files extension
| `watch` | `false` | whether to track file modification times
