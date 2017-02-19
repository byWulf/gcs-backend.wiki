# Elements: pieceContainer_v1
## Description
A piece container handles the possible positions of the pieces.

## Definition for use as parent
    {
        ...
        "parent": {
            "id": "foobar",         //id of this element
            "data": {
                "index": 5
            }
        }
        ...
    }

## Definition for backend and frontend
    {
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