This represents an instance of a running game, including all the moves that have been played to reach the current state.

### <a name="userTurn"><a>userTurn()

Requests the user to enter a move.

On completion, this method returns an object with the properties:
- `move`: the played move under the form of a javascript object. You should not try to interpret the properties in this object as they are completely dependant game implementation
- `finished`: a boolean indicating whether this move ended the game
- `winner`: in case `finished` is `true`, this property indicates who won:
  * `1`: player A (the first player in the game, i.e *White* in Chess)
  * `-1`: player B (the second player, i.e *Black* in Chess)
  * `2`: draw

Once this method resolves, the move has been applied to the match and saved in the list of played moves.

Example:
````Javascript
match.userTurn()
  .then( (result) => {
    if(!result.finished)
      // play next move
  })
````
### abortUserTurn()

Aborts a previous call to [`userTurn()`](#userTurn), causing this pending call to fail.

Generally, there is no need to call this method since the actual user turn ends when the user completes the input. However, the function may be used in case for instance the user ran out of time.

On completion, this method does not return any value.

Example:
````Javascript
var timer = setTimeout( () => {
  match.abortUserTurn();
}, 5000)

match.userTurn()
  .then( (result) => {
    clearTimeout(timer);
    // ...
  })
  .catch( (error) => {
    // error should be "Aborted"
  })
````

### <a name="machineSearch"></a>machineSearch([options])

Requests the best move from the artificial intelligence.

- `options`: an optional javascript object with properties:
  * `level`: an object describing the parameter for the machine level. By default, it is the first level defined in the [[game model configuration]]
  * `threaded`: a boolean indicating whether the artificial should run in a separate thread (javascript Worker). This parameter is ignored on node.js

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

Once this method resolves, the move has **not** been applied to the match, in fact the match state has not changed. You need to call either [`playMove()`](#playMove) or [`applyMove()`](#applyMove).

Example:
````Javascript
match.machineSearch()
  .then ( (result) => {
    match.playMove(result.move)
      .then( () => {
        if(!result.finished) {
          // proceed to next move
        }
      })
  })
````

### <a name="playMove"></a>playMove(move)

applies a move to the match, running visual animations if any. 

- `move`: the move to be played

The method runs animations that may have been defined in the game implementation before resolving. If the move is not valid, the method rejects the returned promise.

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

Example:
````Javascript
match.machineSearch()
  .then ( (result) => {
    match.playMove(result.move)
      .then( (result2) => {
        if(!result2.finished) {
          // proceed to next move
        }
      })
  })
````

### <a name="applyMove"></a>applyMove(move)

applies a move to the match, without running visual animations if any. 

- `move`: the move to be played

The method does not run animations that may have been defined in the game implementation before resolving. If the move is not valid, the method rejects the returned promise.

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

Example:
````Javascript
match.machineSearch()
  .then ( (result) => {
    match.applyMove(result.move)
      .then( (result2) => {
        if(!result2.finished) {
          // proceed to next move
        }
      })
  })
````

### <a name="attachElement"></a>attachElement(element [,options])

Provides a user interface to the match through the given DOM element.

- `element`: a DOM element (like a `DIV`) to attach the game to
- `options`: set [`setViewOptions()`](#setViewOptions)

When a match has just been created from [[`Jocly.createMatch()`|Jocly API Object#createMatch]], it does not provide any user interface. `attachElement()` must be used to display the board and accept user input. Only one element can be attached to a match. When used from node.js, this method fails.

Example:
````Javascript
Jocly.createMatch('classic-chess',(match) => {
  var element = document.getElementById("game-area");
  match.attachElement(element)
    .then( () => {
      // proceed with playing the game
    })
})
````

### <a name="detachElement"></a>detachElement()

Detach the match from a previously attached element.

The initial state of the element is restored. This method fails when used from node.js.

Example:
````Javascript
// attach the match to an element
match.detachElement()
  .then( () => {
  })
````

### <a name="setViewOptions"></a>setViewOptions(options)

Set the options of the user interface.

- `options`: a javascript object with properties:
  * `skin`: the name of the view skin (as defined in the [[game view configuration]])
  * `notation`: boolean, should notation appear on the board (if supported by the game implementation)
  * `showMoves`: boolean, during user input, should possible moves displayed (if supported by the game implementation)
  * `sounds`: boolean, should sounds be played (if supported by the game implementation)
  * `autoComplete`: boolean, should moves automatically be completed during the user input if there is no choice left (if supported by the game implementation). Note that at least one user action (click) is required

Only the parameters specified in `options` are updated. If the match is not attached to an element, the method fails. `setViewOptions` is not supported on node.js.

Example:
````Javascript
match.setViewOptions({
      skin: "skin3d",
      sounds: false
    })
  .then( () => {
  })
````

### <a name="getFinished"></a>getFinished()

### <a name="getTurn"></a>getTurn()

### <a name="getMoveString"></a>getMoveString(move)

### <a name="rollback"></a>rollback(index)

### <a name="save"></a>save()

### <a name="load"></a>load(matchData)

### <a name="copy"></a>copy(match)

### <a name="destroy"></a>destroy()

### <a name="pickMove"></a>pickMove(moveString)
