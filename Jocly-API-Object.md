This is the top level application API access.

### `listGames()`

Returns an object describing all available game types. The keys of the object are the game machine name, for instance `classic-chess` or `brazilian-draughts`, the corresponding value is an object with properties:

- `title`: the human readable name of the game
- `summary`:  a short description of the game
- `thumbnail`: the URL to an image representing the game. When using the API from a browser, the URL is absolute, when from node.js, it is relative to the games directory
- `module`: the name of the module the game belongs to. Games are organized into modules that share a set of resources and generally some code. For instance in the Jocly repository, all Chess variants are implemented within the `chessbase` module

Example:
````Javascript
Jocly.listGames()
  .then( (games) => {
    for(let name in games) {
      let game = games[name];
      console.info(game.title+":",game.summary)
    }
  })
````
### createMatch(gameName)

Creates an instance of the specified game.

- `gameName`: the name of the game type. The list of all available game names can be obtained from a call to `listGames()`

Returns the created [[Match|Match API Object]] object.



