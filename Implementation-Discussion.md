This page describes the technologies to be used to implement suneido.js. Since it's a wiki page, it can host discussions or perhaps even arguments about how to implement suneido.js. But at the end of the day, it will contain direction and guidance for how to implement suneido.js.

A key decision that will drive much of the implementation is what goes in the browser versus the back end? To maintain compatibility with existing Suneido code, putting as much of the execution at possible in the browser is a better fit. The back end is then mostly a data server, and server for the images, JavaScript, HTML templates, etc.

Based on that decision:

* The JavaScript will be written in [TypeScript](http://www.typescriptlang.org/)
* The CSS will be written in [SASS](http://sass-lang.com/)
* We will pick one or more JavaScript and CSS frameworks that support responsive design, and browser-oriented web application design
* We will develop JavaScript and CSS frameworks that supports mapping the Suneido UI model to the JavaScript and CSS frameworks chosen

## JavaScript Frameworks
[Angular.js](https://angularjs.org/) is the heavyweight in this space, but apparently version 2.0, currently in development, is not going to be at all backwards compatible with 1.x. 

[Ember.js](http://emberjs.com/) is highly regarded as well.

It's not clear to me whether these provide UI widgets, or you're expected to find them yourself. The current reigning widget champion is [jQuery](https://jquery.com/) and [jQueryMobile](http://jquerymobile.com/). One very irritating thing about the two jQuery libraries is that they're not compatible. Perhaps you can use jQueryMobile for everything. That would need to be investigated.

[Ran out of time here. :-).]