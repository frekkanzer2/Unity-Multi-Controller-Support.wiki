Page last update: [86f3c8ce774fa336f6b75b43abfe45c7b9454e89](https://github.com/frekkanzer2/Unity-Multi-Controller-Support/commit/86f3c8ce774fa336f6b75b43abfe45c7b9454e89)

***

# GamepadManager (static)
## Properties
`Instance:GamepadManager` Get the GamepadManager instance if exists
## Methods

***

# GamepadManager (instance)
## Properties
`MainGamepad:IGamepad` Get the main gamepad of the game (it's useful to see who is the first player)

`Associations:List<PlayerControllerAssociationDto>` Get every saved association between player ID and gamepad ID
## Methods
`DisplayGamepadsStatus():void` Print every compatible connected gamepad inside the console, by showing its status

`ReloadAvailableGamepads():void` Removes every connected gamepad and executes a new scan to connect every new gamepad

`AddAssociation(int playerNumber, int gamepadId):void` Save an association between specified player and gamepad

`RemoveAssociation(int playerNumber, int gamepadId):void` Remove every association between specified player and gamepad