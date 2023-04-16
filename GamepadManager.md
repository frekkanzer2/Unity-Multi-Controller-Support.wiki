Page last update: [768af94eda47136a3391c9a4f98f094e776e2261](https://github.com/frekkanzer2/Unity-Multi-Controller-Support/commit/768af94eda47136a3391c9a4f98f094e776e2261)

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

`GetAssociationByPlayerNumber(int playerNumber):PlayerControllerAssociationDto` Get the association related to the specified player number

`GetAssociationByGamepadId(int gamepadId):PlayerControllerAssociationDto` Get the association related to the specified gamepad id

`RemoveAssociation(int playerNumber, int gamepadId):void` Remove every association between specified player and gamepad

`GetGamepadById(int id):IGamepad` Get the gamepad with the specified id

`GetGamepadByIndex(int index):IGamepad` Get the gamepad indexed with the specified value inside the Gamepad Manager

`GetGamepadByAssociation(PlayerControllerAssociationDto pcaDto):IGamepad` Get the gamepad related to the specified association