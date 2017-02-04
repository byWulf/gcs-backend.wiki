# Elements: cardListContainer
## Description
A flat list of cards lying on the table. If `"side": "front"`, the players will see the front sides of the cards. If `"side": "back"`, the front sides will not be transfered to the clients.

## Definition
    {
        "id": "cardListContainer_1",             //Use any id for identification
        "type": "cardListContainer",
        "version": "1.0.0",
        "parent_id": "centerContainer",
        "side": "front"                          //"back", "front"
    }

## Events
* [default events](events-elements-default)

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  
* [board](elements-board)  