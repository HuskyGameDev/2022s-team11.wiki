In Gr4PP-L, our movement system operates in the state-based design pattern. This means that each state (running, airborne, sliding, etc.) has isolated code for variables, methods, and other operation. Each state handles operations differently, including changing between states.

# MovementState
The `MovementState` class that all movement states inherit from necessitates that you implement the following methods in a new state:
* `Exit()` handles logic that is called when the state is moved out of.
* `Enter()` handles logic that is called when the state is moved into.
* `CheckInputBuffer()` handles player inputs that other states have buffered. See `MovementStateMachine`'s `BufferInput()` and `CheckBufferedInputsFor()` implementations for more information.<br>
### The following methods get automatically called every frame a state is active, and in this order:
* `HandleInput()` reads all the inputs that the state is concerned with, and sets the appropriate flags. **Do not handle physics in this method.**
* `LogicUpdate()` handles all logic that must be run every frame. After this method, the state specified in the `_transitionToState` variable will be switched to. **Do not handle physics in this method.**
### The following methods get automatically called on a fixed period of time while a state is active, and in this order:
* `PhysicsUpdate()` handles all physics-related logic. **Do not handle input in this method.**

***
<br><br>In addition, `MovementState` has a few helpful protected variables that you may find useful:
* `PlayerManager _owner` references the `PlayerManager` script that is holds the state machine responsible for movement, along with components and general player information.
* `Rigidbody2D _rb` references the `_owner`'s RigidBody2D component. This is useful for physics. (identical to `_owner.PlayerRigidbody`)
* `bool _uncheckedInputBuffer` is a flag denoting that the input buffer should be checked. It will automatically be set to `true` when you enter a state. It's recommended that you handle any possible buffered inputs when you enter a state, then set the flag to false.
* `MovementStateMachine _sm` references the `MovementStateMachine` instance that handles state changing and state-related data. Use this to handle changing away from your state. See `MovemoventStateMachine`'s implementation for more information.
* `float _stateEnterTime` automatically records the game time when your state is switched into.
* `Vector2 _input` automatically stores horizontal and vertical input, each from -1 to 1.
* `bool IsGrounded` returns whether the player's grounding box overlaps with a ground tile. Not for external use. Code outside of the state machine should determine whether the player is grounded by what state the state machine is in.
* `MovementState.States? _transitionToState` holds the state that should be transitioned to at the end of this frame. Set this variable to allow the state machine to move states. If it's null, no change will take place. 