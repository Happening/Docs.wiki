## Functions

#### `width()`
Returns the width of the viewport.

#### `height()`
Returns the height of the viewport.

#### `active()`
Returns `True` if the current page is active.

#### `back(count)`
Calling `Page.back()` navigates the app back one page.
You can supply a number to go back multiple pages in sequence.

#### `up()`	
This navigates the app 'up', going to the parent of the current page.

#### `nav(request) (env)`
Navigates to a new page, either trough setting a new pagestack object or describing a render function directly.
For more information about setting up a navigation structure, see For more information about setting up a navigation structure, see [Your first plugin](Your first plugin)

##### providing a page object
In most cases you want to provide an object with key `0` and a unique identifier for the page it leads to. You then use this identifier in the beginning of exports.render to call the desired page renderer.

You can also supply additional fields to provide more information to the new page.

In this example a new page is called with an additional parameter:
```coffeescript
Dom = require 'dom'
Page = require 'page'
Ui = require 'ui'

renderAvenger = !->
    Ui.button "Go back", !->
        Page.back()
    Dom.section !->
        Dom.text "You have chosen"
        Dom.h4 "" + Page.state.get("name")
        Dom.text "Look, I have an URL: " + Page.state.get("0")
        Dom.userText "But it doesn't include the value of 'name', thus when you refresh this page, you get problems."

exports.render = ->
    if Page.state.get(0) is "avenger"
        # If we don't return, the rest of this function will also render.
        return renderAvenger()

    # render the parent page.
    Dom.section !->
        Dom.h2 "Select an Avenger"
        Ui.list !->
            Ui.item "Iron Man", !->
                Page.nav {0:"avenger", "name": "Iron Man"}
            Ui.item "Captain America", !->
                Page.nav {0:"avenger", "name": "Captain America"}
            Ui.item "Hulk", !->
                Page.nav {0:"avenger", "name": "Hulk"}
            Ui.item "Thor", !->
                Page.nav {0:"avenger", "name": "Thor"}
            Ui.item "Black Widow", !->
                Page.nav {0:"avenger", "name": "Black Widow"}
            Ui.item "Hawkeye", !->
                Page.nav {0:"avenger", "name": "Hawkeye"}

```

This has one problem. If the user reloads the page, the plugin loses the page object. It knows which page to be loaded because of the URL.
We can do the same with the additional parameters. Simply prefix the key with a question mark to make them URI components.

Example:
```coffeescript
Dom = require 'dom'
Page = require 'page'
Ui = require 'ui'

renderAvenger = !->
    Ui.button "Go back", !->
        Page.back()
    Dom.section !->
        Dom.text "You have chosen"
        Dom.h4 "" + Page.state.get("?name")
        Dom.text "Look, I have an URL: " + Page.state.get("0") + ". Note that the URL contains '?name=<escaped name>'"

exports.render = ->
    if Page.state.get(0) is "avenger"
        # If we don't return, the rest of this function will also render.
        return renderAvenger()

    # render the parent page.
    Dom.section !->
        Dom.h2 "Select an Avenger"
        Ui.list !->
            Ui.item "Iron Man", !->
                Page.nav {0:"avenger", "?name": "Iron Man"}
            Ui.item "Captain America", !->
                Page.nav {0:"avenger", "?name": "Captain America"}
            Ui.item "Hulk", !->
                Page.nav {0:"avenger", "?name": "Hulk"}
            Ui.item "Thor", !->
                Page.nav {0:"avenger", "?name": "Thor"}
            Ui.item "Black Widow", !->
                Page.nav {0:"avenger", "?name": "Black Widow"}
            Ui.item "Hawkeye", !->
                Page.nav {0:"avenger", "?name": "Hawkeye"}
```

Your given parameter is always parsed to a hash. Two shortcuts exist:
`Page.nav {0:"newPage"}`, `Page.nav ["newPage"]` and `Page.nav "newPage` All resolves the same.

`Page.nav {0:"newPage", 1: "additional"}` and `Page.nav ["newPage", "additional"]` are effectively the same as well.


##### providing a render function
Request contains a function that describes the new page. This creates an anonymous page that is not routable.  
```coffeescript
	Page = require 'page'
	Dom = require 'dom'
	Ui = require 'ui'

	Ui.button "Goto new page", !->
		Page.nav !->
			Ui.button "Go back", !->
				Page.back()
			Dom.section !->
				Dom.text "Whoa, a Whole new page!"
```
It is a good idea to define the contents of the page separate from the navigation event:
```coffeescript
	Page = require 'page'
	Dom = require 'dom'
	Ui = require 'ui'

	myPage = !->
		Ui.button "Go back", !->
			Page.back()
		Dom.section !->
			Dom.text "Whoa, a Whole new page!"

	Dom section !->
		Ui.button "Goto new page", !->
			Page.nav myPage
```

#### `setFooter(content) (env)`
Per default, this creates a big button on the bottom of the screen and is always visible. `content` Takes an object with a `label` field containing a string, and an `action` field containing an function.

Exmple:
```coffeescript
	Page = require 'page'
	Modal = require 'modal'

	Page.setFooter
		label: ("This is a large footer")
		action: !-> Modal.show("Footie, footie, fooie!")
```

Example with giving label a function:
```coffeescript
client.coffee:
	Dom = require 'dom'
	Modal = require 'modal'
	Page = require 'page'

	Page.setFooter label: !->
		if !(ar = Db.shared.get "attendance")?
			Dom.text tr("Join in!")
		else
			Dom.text if ar then tr("Don't go") else tr("Join in!")
	, action: !->
		Server.sync 'join', !->
			if (value = Db.shared.get "attendance")?
				Db.shared.modify "attendance", (v) -> !v
			else
				Db.shared.set "attendance", true

server:coffee
	exports.client_join = !->
		Db.shared.modify "attendance", (v) -> !v
```

Alternatively, you can use it similar to `Dom.div`:
```coffeescript
	Page = require 'page'
	Dom = require 'dom'

	Page.setFooter !->
		Dom.style
			backgroundColor: '#333'
			borderTop: 'solid 1px #666'
			color: '#aaa'
		Dom.div !->
			Dom.style Box: "middle center"
			Dom.div !->
				Dom.style
					padding: '6px 8px'
				Dom.text "Footers are part of the Dom and can contain other elements and styling"
```

#### `setBackgroundColor(color)`
Change the background color of the div enclosing your Main.
Normally, you would just change the background color in your main div. But since iOS 'overscrolls' the enclosing div is revealed.

Simple Example:
```coffeescript
	Page = require 'page'

	Page.setBackgroundColor '#191919'
```

#### `setActions(actions) (env)`
This adds a button in the top bar.

If there is only a single action in this bar, it will be shown with it's icon. If there are multiple, the icon will change to a 'more actions' icon, opening a modal revealing all the actions. For this situation, setting the 'label' field is advised.

`actions` is either a single object describing an action, or an array containing similar objects.

Each object has three fields:

`icon` can either be an uri to an image: `icon: Plugin.resourceUri 'trash.png'`; or a name of an standard icon: `icon: 'trash'`

`label` is the name of the action. This is used in the modal when multiple actions are available.

`action` is filled with the function that is called when the user performs the action.

Example for a single action:
```coffeescript
	Page = require 'page'
	Modal = require 'modal'

	Page.setActions
		icon: 'trash'
		label: 'remove photo'
		action: !->
			Modal.confirm null, "Remove photo?", !->
				Server.sync 'remove', photoId
```

Example for multiple actions:
```coffeescript
	Page = require 'page'
	Modal = require 'modal'

	Page.setActions	[
		icon: Plugin.resourceUri('pie.png')
		label: 'pie'
		action: !->
			Modal.show ("Hmm, pie.")
	,
		icon: 'cake'
		label: 'real cake'
		action: !->
			Modal.show ("This cake is nice too!")
	]
```

#### `onBackButton(callback)`
You can provide a function to be called when an user used the hardware back button on Android. This can be useful if you want to clean something up when the user navigates away from the screen.

###Bar related functions
#### `nearBottom() (env)`
Returns `False` if the screen is not scrolled to the bottom. And `true` if it is.

#### `anchorDown() (env)`
Forces the screen to scroll to the bottom.

#### `scroll(where, animate) (env)`
Lets the screen scroll to a certain place.

`where` Either has a value in pixels measured from the top or `'down'` to go to the bottom of the page.
`animate` is either `true` or `false` wheater or not you want the scroll to be instant or smooth.

#### `setTitle(title) (env)`
Set the subtitle on top of the page. The upper title cannot be set and will always be the group name.