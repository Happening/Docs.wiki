## Functions

#### `render(opts)`
Renders an icon.
- `data`: name of an icon, see list below.
- `color`: a color (e.g. #666), per default it's plugin.colors().highlite
- `style`: supply a css hash.
- `cls`: additional class assignment
- `onTap`: provide callback function for an onTap event
- `size`: provide size in pxiels, without 'px', per default: 26.

The list if available icons can be found  [here](https://happening.im/static/plugicons.html). 

Example:
```coffeescript
Dom = require 'dom'
Icon = require 'icon'
Plugin = require 'plugin'
Modal = require 'modal'

Dom.section !->
	Icon.render
		data: 'clock'
		size: 50
		color: '#666'
		onTap: !->
			Modal.show ("Time is " + new Date(Plugin.time() * 1000).toString() )
		style: {display: 'block', margin: "10px auto", padding: '10px'}
```