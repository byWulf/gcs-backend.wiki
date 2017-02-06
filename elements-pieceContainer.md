# Elements: pieceContainer
## Description
A piece container handles the possible positions of the pieces.

## Definition for backend and frontend
    {
        "id": "pieceContainer_1",             //Use any id for identification
        "type": "pieceContainer_v1",
        "parent_id": "board_0",
        "positions": [{
            "x": 5,
            "y": 10
        }, ...]
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
_none_

## Can be attached to
* [board](elements-board)  
* [tile](elements-tile)  
* [card](elements-card)  
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  