Page last update: [56868292c0d2fb9609ee18f6bdee2685e82feb2d](https://github.com/frekkanzer2/Unity-Multi-Controller-Support/commit/56868292c0d2fb9609ee18f6bdee2685e82feb2d)

***

# GamepadManager (static)
## Properties
`Instance` Get the GamepadManager instance if exists
## Methods

***

# GamepadManager (instance)
## Properties
`MainGamepad` Get the main gamepad of the game (it's useful to see who is the first player)

`Associations` Get every saved association between player ID and gamepad ID
## Methods
`DisplayGamepadsStatus()` Print every compatible connected gamepad inside the console, by showing its status

`ReloadAvailableGamepads()` Removes every connected gamepad and executes a new scan to connect every new gamepad

`AddAssociation(int playerNumber, int gamepadId)` Save an association between specified player and gamepad

`RemoveAssociation(int playerNumber, int gamepadId)` Remove every association between specified player and gamepad