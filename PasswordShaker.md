`PasswordShaker` is a standalone class implementing some routine tasks related to one-way password encryption.

It's presumed to be one of the [Application](Application)'s `globals`, to be injected in each related [Job](Job) instance:

```js
// MyApplication.js:
const {PasswordShaker} = require ('doix')

module.exports = class extends Application {
  constructor (conf, logger) {
    super ({	    	
      logger,
      globals: {
        conf,
        pwd: new PasswordShaker ({
          path:       conf.auth.pepper_file,
//        algorithm: 'sha256',
//        encoding:  'hex',
        }),
//...

// users.js (setting password):
do_set_password_users:
    async function () {
    	const {db, rq: {id, password}, pwd} = this
        const salt = pwd.sprinkle (32), 
        const password = pwd.cook (p1, salt)
        return db.update ('users', {id, salt, password})
    }

// sessions.js (checking password):
do_create_sessions: 
    async function () {
    	const {app, db, rq: {data: {login, password}}} = this
    	const u = await db.getObject ('SELECT * FROM users WHERE login = ?', [login])
        if (!this.pwd.test (u.password, password, u.salt)) throw //...
```

# Constructor 
The only parameter is the bag of options (see below).
## Options
| Name  | Default | Description
| ----------| --| -------- | 
| `path` | | The absolute path to the [pepper](https://en.wikipedia.org/wiki/Pepper_(cryptography)) file
| `algorithm` | 'sha256' | the argument for [createHash](https://nodejs.org/docs/latest/api/crypto.html#cryptocreatehashalgorithm-options)
| `encoding` | 'hex' | how binary data is represented in strings

# Computed property
## `pepper`
The getter of this property reads the file at `path` (without any caching) and returns its content as a `Buffer` instance.

It may be overridden in descendants to provide other sources for `pepper` values.

# Methods
## `cook (raw, salt)`
Computes the hash of the concatenation of `pepper`, `salt` and `raw` according to `algorithm` and returns it as a string using the `encoding`.

## `test (hash, raw, salt)`
Compares `hash` to the result of `cook (raw, salt)` using [crypto.timingSafeEqual](https://nodejs.org/docs/latest/api/crypto.html#crypto_crypto_timingsafeequal_a_b).

## `sprinkle (amount)`
Generates `amount` random bytes and returns them as a string using the `encoding`.