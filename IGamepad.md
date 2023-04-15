Page last update: [56868292c0d2fb9609ee18f6bdee2685e82feb2d](https://github.com/frekkanzer2/Unity-Multi-Controller-Support/commit/56868292c0d2fb9609ee18f6bdee2685e82feb2d)

***

# IGamepad (interface)
## Properties
`Id:string` Get the assigned gamepad id

`Type:string` Get the gamepad type (Xbox, Joycon, etc.)

`ControllerSpecificStatus:string` Get the gamepad status

`Status:string` Get the gamepad complessive status
## Methods
`SetGamepadEventHandler(IGamepadEventHandler eventHandler):void` Set an handler that will do things when the controller throws events (like button pressure)

`IsConnected():bool` Get the connection status of the controller

`IsButtonPressed(IGamepad.Key key, IGamepad.PressureType pressure):bool` Knows if the specified button is pressed on the controller with the specified pressure mode

`GetAnalogMovement(IGamepad.Analog analog):Vector2` Get left or right analog values with the range [-1, 1]