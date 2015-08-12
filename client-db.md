Access the synchronized data store client-side.
	
There are two synchronized stores available: _shared_ and _personal_. The shared store synchronized across all devices of all happening members. The personal store synchronizes between or all devices of the current happening member. Writes should be done server-side.

A simple chat example, client-side code:

```coffeescript
Db = require 'db'
Dom = require 'dom'

if messages = Db.shared.ref("messages")
	messages.iterate (message) ->
		# using reactive iteration, see the obs module for how this works
		Dom.div ->
			Dom.text message.get('text')

sendMessage = (text) ->
	require('server').call "sendMessage", text
```

Server-side code:

```coffeescript
Db = require 'db'

exposed.client_sendMessage = (info, text) ->
	maxId = Db.shared.modify (v) -> (v||0)+1
	Db.shared.set "messages", maxId, {text: text}
```

Also see the [`db` server module](api/server/db) reference.

Additionally, there is an `admin` store that is shared between all happening admin, and a `local` store: it is writable as well and changes are only saved on the local device. Use it as scratch space.

## Functions

#### `shared(key)`
Access the read-only observable hash that represents the shared store.

#### `personal(key)`
Access the read-only observable hash that represents the personal store.

#### `admin(key)`
Access the read-only observable hash that represents the shared admin store.

#### `local(key, val?)`
Access the observable hash that represents the local store.