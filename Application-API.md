## Basics

You can integrate Jocly on either:

- the browser: a Web page, a HTML5 mobile app (via [Ionic](https://ionicframework.com/)/[Cordova](https://cordova.apache.org/)), a HTML5 desktop app (via [Electron](https://electron.atom.io/) or [Nwjs](https://nwjs.io/))
- node.js: server or local applications

We assume that the entry point of the Jocly Application API is a `Jocly` variable you obtain:

- on a browser, by inserting `<script src="jocly/jocly.js"><script>` (`Jocly` is now a global variable)
- on node.js, via `const Jocly = require("jocly");`

Methods from the Jocly Application API never returns a value directly and you should never assume that an action has been performed right after you called the corresponding method. Instead, all methods return [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) objects.

Example:

````Javascript
Jocly.listGames()
  .then(function(games) {
    // do something with the games array
  });
````

## API Objects

- [[Jocly|Jocly API Object]]: access to the Jocly top-level features
- [[Match|Match API Object]]: instance of a running game
