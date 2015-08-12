Schedules an `onTimer` event at a later time.

```coffeescript
exports.client_doLater = !->
	Timer = require 'timer'
	Timer.set 15000, 'onMyTimer', {bla: "my argument"}

exports.onMyTimer = (arg) !->
	log "A new message awaits!"
```

## Functions

#### `set(timeMs, name="onTimer", arg?)`
Create a timer. When the timer is due, `exports[name]` will be called with `arg` as its argument (or plural arguments, in case `arg` is an array).

#### `cancel(name,arg?)`
Cancels a previously set timer. Both `name` and `arg` should match, unless `arg` is an array, in which case the array can be partial and will be prefix matched.