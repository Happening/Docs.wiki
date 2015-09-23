Obtain information about users and groups

##Functions

#### `memberId`
Obtain the member id of the user calling the server.

Example:
```coffee
client.coffee:
	Db = require 'db'
	Dom = require 'dom'
	Ui = require 'ui'
	Modal = require 'modal'

	Dom.section !->
		Dom.h4 "You opinion about the following:"
		Ui.bigImg "http://imgs.xkcd.com/comics/voice.png", !->
			Dom.style
				'height': 362
				'width': 281
		Dom.div !->
			if Db.shared.get 'comment'
				Dom.userText Db.shared.get('comment', 'value')
				Dom.userText "\n *By: " + Db.shared.get('comment', 'user') + "*"
			else
				Dom.userText "*No comment yet*"
		Ui.button "Comment", !->
			Modal.prompt "What do you think about this?", (val) !->
				Server.call 'comment', val
		Ui.button "Remove comment", !->
			Server.call 'removeComment'

server.coffee:
	Db = require 'db'
	Plugin = require 'plugin'

	exports.client_comment = (data) !->
		Db.shared.set 'comment' {"value": data, "user", Plugin.memberId()} 
```
#### `uuid (memberId)`
Returns the unique user id in exchange for the group-bound member Id.
The uuid is unique for that user through the entire system, and can be used to identify a user through multiple plugins.

Example:
```coffee
server.coffee:
	Plugin = require 'plugin'

	userUuid = Plugin.uuid Plugin.memberId()
```

#### `groupName()`
	Returns the group name as a string.

#### `userName(id=memberId())`
Returns the screen name for user.

#### `userAvatar(id=memberId())`
Returns the  key of avatar for user, or false if there's none. 
The only practical usage of this is to feed it into Ui.avatar.

#### `assertAdmin()`
Throws an error when the current user is not an admin.

#### `isAdmin(id=memberId())`
Returns a boolean indicating the user is flagged as admin.

#### `userIsBanned(id=memberId())`
Returns a boolean indicating the user is banned.

#### `isMock(id=memberId())`
Returns a boolean indicating the user is flagged as mock user.

#### `ownerId()`
Returns the id of the person who initiated the plug-in

#### `created()`
Returns an epoch timestamp from when this plug-in instance has been created.

#### `time()`
Returns the current server time as an UNIX epoch in seconds.

#### `groupCode()`
Returns the code used for this plugin/group combination. As notes in the URL. (example: '13c')
The number stands for the group. The character for the plugin.

#### `groupId()`
Returns just the number used to identify the group.
