# Methods: button.click
## Description
If a button is clicked, the system first checks, if the button is  
* visible to the player
* clickable by the player

If these conditions match, the method call is forwarded to the game.

## Definition
    {
        "action": "elementMethod",
        "player": 4,                  //playerIndex, who did this action
        "method": "button.click",
        "elementId": "button_1"
    }