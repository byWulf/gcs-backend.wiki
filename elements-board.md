# Elements: board
## Description
This symbolizes a game board with a background image.

## Definition for backend and frontend
    {
        "id": "board_1",             //Use any id for identification
        "type": "board_v1",
        "parent_id": "centerContainer",
        "image": "images/board.png"
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  