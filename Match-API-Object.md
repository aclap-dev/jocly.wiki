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
match.userTurn()
  .then( (result) => {
    // ...
  })
  .catch( (error) => {
    // error should be "Aborted"
  })

setTimeout( () => {
  match.abortUserTurn()
    .catch( (error) => {
      // userTurn probably already resolved
    })
}, 5000)
````

### <a name="machineSearch"></a>machineSearch([options])

Requests the best move from the artificial intelligence.

- `options`: an optional javascript object with properties:
  * `level`: an object describing the parameter for the machine level. By default, it is the first level defined in the [[game model configuration]]
  * `threaded`: a boolean indicating whether the artificial should run in a separate thread (javascript Worker). This parameter is ignored on node.js

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

Once this method resolves, the move has **not** been applied to the match, in fact the match state has not changed. You need to call either [`playMove()`](#playMove) or [`applyMove()`](#applyMove).

### <a name="playMove"></a>playMove(move)

applies a move to the match, running visual animations if any. 

- `move`: the move to be played

The method runs animations that may have been defined in the game implementation before resolving. If the move is not valid, the method rejects the returned promise.

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

### <a name="applyMove"></a>applyMove(move)

applies a move to the match, without running visual animations if any. 

- `move`: the move to be played

The method does not run animations that may have been defined in the game implementation before resolving. If the move is not valid, the method rejects the returned promise.

On completion, this method returns an object with the same properties as the ones from [`userTurn()`](#userTurn).

### <a name="attachElement"></a>attachElement(element [,options])

### <a name="detachElement"></a>detachElement(element)

### <a name="setViewOptions"></a>setViewOptions(options)

### <a name="getFinished"></a>getFinished()

### <a name="getTurn"></a>getTurn()

### <a name="getMoveString"></a>getMoveString(move)

