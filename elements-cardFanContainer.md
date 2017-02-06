# Elements: cardFanContainer
## Description
Cards will be displayed vertically in a fan, like a player is holding them in his hand.

There may only be one cardFanContainer for each player.

## Definition for backend and frontend
    {
        "id": "cardFanContainer_1",             //Use any id for identification
        "type": "cardFanContainer_v1",
        "parent_id": "playerContainer_0",
        "inverted": false                      //true, if the player must not know the front sides, but all other players
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
_none_

## Can be attached to
* [playerContainer](elements-playerContainer)  