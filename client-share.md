Allows the sharing of content with apps outside of happening.

#### `share(title, body)`
Both title and body must be strings.
Note that title is only used on Android.

Example:
```coffeescript
Dom = require 'dom'
Share = require 'share'
Ui = require 'ui'

Dom.section !->
	Dom.h4 "Share a tought"
	Ui.bigButton "Share a thing", !->
		Share.share "A penny for your thoughts", "I think, therefore I am."
```