# server: `db`

Access the synchronized data store server-side.
	
There are three synchronized stores available: _shared_, _admin_ and _personal_. The shared store synchronized across all devices of all happening members, admin synchronizes with all devices owner by happening admins, and the personal store syncs between all devices of a specific happening member. Writes can only be done server-side.

See the [`db` client module](api/client/db) reference for documentation about the various functions dedicated to manipulating the database.

Example:
```coffeescript
server.coffee:
	Db = require 'db'

	exports.client_add = (data) !->
		pos = Db.shared.incr 'itemsLength' #we keep track of how many items we have in the list.

		Db.shared.set 'items', pos, data #add entree to the list

client.coffee:
	Dom = require 'dom'
	Ui = require 'ui'
	Modal = require 'modal'
	Server = require 'server'

	Dom.section !->
		Dom.h4 "A shared list"
		Ui.list !->
			Db.shared.iterate 'items', (myItem) !->
				Ui.item !->
				Dom.text myItem.get()
			Ui.bigButton "Add", !->
				Modal.prompt "Add new item", (value) !->
					Server.call 'add', value
```