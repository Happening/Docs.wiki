# Your first plugin

In this walk-through, we'll build a Todo plugin with which happening members manage a shared to-do list.
	
We will use CoffeeScript as implementation language (which is recommended, although the Happening platform also supports vanilla Javascript). If you're unfamiliar with CoffeeScript, check out its [website](http://coffeescript.org).

## Setup

First, open this document on your desktop computer by navigating to [https://develop.happening.im] and logging in with your account.

Make sure you have **git** installed on your desktop computer. Then, follow the instructions on the plugin settings page of your new "My plugin" in the "My plugins" happening:

	git clone https://github.com/happening/Example.git
	cd Example

This will setup the Example plugin template.
	
Next, run the `./deploy {code}` command as displayed on the plugin settings page. This is the way to push code (updates) to the platform. If the bundle verifies sanity checks, your code will usually be up-and-running on your phone in about a second.

## Plugin structure

Our plugin will feature 2 screens: an _overview_ screen to show which items are currently on the list and an _add_ screen to add a new to-do item.

```coffeescript
Page = require 'page'
Plugin = require 'plugin'

# This is the main entry point for a plugin:
exports.render = ->
	screen = Page.state.get(0)
	if screen == 'add'
		Page.setTitle "Add to-do item"
		renderAdd()
	else
		Page.setActions Plugin.resourceUri('icon-add-48.png'), ->
			Page.nav ['add']
		renderOverview()

renderAdd = ->
	# Implementation will follow later.

renderOverview = ->
	# Implementation will follow later.

```

We will save this file as `client.coffee`, the main client-side module for our plugin. Happening uses a relative straight-forward module system: use the `require` function to load other modules (either system modules like `page` and `plugin`, or other files from your plugin bundle), and expose functionality (functions, variables) on modules on the `exports` object. The module that is defined in `client.coffee` exports the `render` function that will be called by the system when a plugin screen needs to be rendered.

In the code above, we start by loading the [`page` module](api/client/page). As a coding style we begin module variable names with an uppercase letter. The `Page.state` property is an *observable variable* (more about these in the next section) representing the current page state, like what you'd find in an URL and a bit more. In our render function, we inspect the observable's data (in particular its `0` key, which is the first path element) to determine what needs to be rendered.

In the rendering functions, we use `setTitle` and `setActions` functions of the `page` module to define what the screen bar should look like. When the add icon is tapped, we use `nav` to navigate to a new screen. The state for this new page has only one path element: 'add', exactly what we were testing for earlier. `resourceUri` of the [`plugin` module](api/client/plugin) is used to yield the URI of an appropriate icon for the add action. `icon-add-48.png` is a system provided icon, but this could also point to a resource that is included in the plugin. 

<!---
Finally, we import the `tr` function from the [`i18n` module](api/client/i18n) in our plugin namespace. It is recommended to wrap all translatable strings with this function to prepare for future internationalization.

Experienced CoffeeScript developers will note the non-standard `!->` syntax. It is used to define non-returning functions. This syntax will prove especially useful when using the `dom` module to describe HTML layouts.
-->

## Exclamation mark
In the example codes scattered on this wiki you will notice the use of an exclamation in front of the function definition. ```Dom.div !-> Dom.text "Hello World"```
This is something we added to the compiler. What it does, is remove the automatic return value Coffeescript makes for you.

```coffeescript
testA = ->
	5 + 5

testB = !->
	5 + 5

# Become, respectively:

var testA;
var testB;

testA = function() {
	return 5 + 5;
};

testB = !function() {
 	5 + 5;
};
```

## Observable data and `db`

Happening encourages a reactive programming style, similar to what's used by frameworks such as AngularJS and Flux. This means that data is stored in *observable variables*. An observable variable is special, because code that inspects its value gets re-executed when the value changes later on. Also, side-effects from the earlier execution (such as DOM element creation) can be automatically cleaned/negated.

The [`obs` module](api/client/obs) defines the tools to work with observable variables and to have code *observe* these variables.

For our plugin, we will define a data mapping of our list of to-do items to a single value that will indicate the amount of to-do items that are still uncompleted.

```coffeescript
Obs = require 'obs'

todoCountObs = (todoItems) ->
	count = Obs.create(0)
	todoItems.iterate (item) ->
		if !item.get('completed')
			count.modify (v) -> v+1
			Obs.onClean ->
				count.modify (v) -> v-1
	count
```

If this seems daunting, have a look at the [`obs` module](api/client/obs) for a more in-depth explanation of what's going on. In our experience, the observable API is the hardest part to understand for aspiring Happening developers, but, once understood, one of its most powerful tools.

We are going to take it one step further. Happening exposes an API that automatically synchronizes Observable data between all participants of a Happening. Writing to this data store is done from _server_ code. 

For our plugin, we will save to-do list items in this synchronized observable store:

```coffeescript
Plugin = require 'plugin'
Db = require 'db'

exports.client_addItem = (title) ->
	maxId = Db.shared.modify 'maxId', (v) -> (v||0)+1
	Db.shared.set 'items', maxId,
		title: title
		by: Plugin.memberId()
		time: new Date().getTime()
```

We will save this file as `server.coffee`, indicating that its code will run on the Happening servers. The modules we use, [`db`](api/server/db) and [`plugin`](api/server/plugin) are _server side_ APIs. Their semantics, though, are similar to their client side equivalents.

In this code, we define an RPC callback, a piece of code that can be invoked by client code, named `addItem`. It adds a new to-do item to the data store under the key `/items/{maxId}`. Observables can be used hierarchical, and by saving the data under a single `/items` key, we can iterate through it easily when the list needs to be rendered at the client. 

## Defining `dom` layouts

The final piece of the puzzle is rendering our screens. We start with our overview screen:

```coffeescript
Db = require 'db'
Dom = require 'dom'
Ui = require 'ui'

renderOverview = ->
	items = Db.shared.ref('items')
	return if !items # there's no items object yet
	Ui.list ->
		# We've just added a list UI element (just a styled div) to the dom.
		# Within it's scope, we can emit it's children.
		items.iterate \
			(item) ->
				Ui.item ->
					Dom.text item.get('title')
					if item.get('completed')
						Dom.style { textDecoration: 'line-through' }
			,
			(item) ->
				- item.get('time') # indicates sort order of dom elements

	todoCount = todoCountObs(items)
	Dim.div ->
		Dom.text "You still have \#{todoCount.get()} things to do!"
```

The magic of the [`dom` module](api/client/dom) lies in its _reactivity_: it uses the observable semantics to define new observer contexts for each element drawn, re-drawing the smallest possible subtrees when data changes. In the code above, new to-do items (for instance created by other users) will be added to the DOM hierarchy efficiently and without redrawing the other elements.

Note that it is impossible to draw elements without the `dom` module (or helpers like `ui` that call `dom` on your behalf). Direct access to the browser's DOM is disabled for [security reasons](platform/sandbox).

## Using forms

Our final screen will use the [`form` module](api/client/form) to gather user input and add a to-do item. Using the `form` module is not strictly necessary (one could use `dom` directly instead), but highly recommended to achieve a good user experience on all platforms.
```coffeescript
	Form = require 'form'
	Server = require 'server'

	renderAdd = !->
		Form.setPageSubmit (values) !->
			Server.call 'addItem', values.title

		Form.input
			name: 'title'
			title: "To-do item title"
```
We use the [`server` module](api/client/server) to invoke our server side RPC function.

## Splitting up your code
If you split up your code into several files you want to 'require' the external files.
To do this, you need to name the external files appropriately.
For example: If you want to require a file called 'rand' from client.coffee, the external file must be named `rand.client.coffee`. In client.coffee you simply state `require 'rand'`.

## Final words

The complete code of our Todo example plugin can be found at https://github.com/happening/Todo. The `happening` repository also contains the sources of Featured Happening plugins (such as Chat and Gallery) that use more advanced concepts. You are encouraged to take a look at these sources.

## See also

- [Submitting your plugin](platform/submission)
- [Example plugins on Github](https://github.com/happening)

## Feedback

Please [let us know](mailto:team@happening.im) if you have any suggestions for this walk-through.
