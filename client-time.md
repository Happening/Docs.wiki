Time widgets.

## Functions

#### `deltaText(timestamp,offsetTemplate?)`

Reactively render time-ago/time-till-event as `Dom.text`. `timestamp` should be an observable value, or regular function, returning a unix timestamp (no milliseconds). `offsetTemplate` can be either `"default"`, `"short"` or `"countdown"`.

```coffeescript
Time = require 'time'
Dom = require 'dom'
Obs = require 'obs'

time = Obs.create(new Date()/1000)

Dom.div ->
	Time.deltaText time

	Dom.onTap !->
		time.modify (v) -> v+120
```