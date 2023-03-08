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
        pwd: new PasswordShaker ({path: conf.auth.salt_file}),
//...

// sessions.js:
do_create_sessions: 
    async function () {
    	const {app, db, rq: {data: {login, password}}} = this
    	const u = await db.getObject ('SELECT * FROM users WHERE login = ?', [login])
        if (!this.pwd.test (u.password, password, u.salt)) throw //...
```