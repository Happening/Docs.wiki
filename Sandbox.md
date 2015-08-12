Plugin code is subject to a statically-checked Javascript sandbox to prevent code from "breaking out" (eg. accessing data from other plugins or happenings, misleading users by breaking user interface elements, etc). Static checking is done when submitting the plugin bundle.

To maintain the sandbox, some features that a web developer has come to know and use in normal HTML5 apps are unavailable:
- direct access to DOM elements
  (users could follow the dom tree up and change the content of a parent element, or could use fixed positioning to draw over core user interface elements to mislead users)
- direct access to Event objects
  (users could retrieve a DOM element from it)
- direct access to the window object and APIs like localStorage

Instead, APIs are provided to accomplish similar tasks. Most notably, access to the DOM has been abstracted by the [`dom` module](api/client/dom) that uses a reactive programming paradigm to describe layouts.

Server-side code runs on custom v8 instances. Only core Javascript library (like Math and JSON) is available (this is not Node.js), apart from our own [server-side API](api/server) of course.