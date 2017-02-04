# Elements: pieceContainer
## Description
A piece container handles the possible positions of the pieces and defines, who they can be grouped/stacked.

## Definition
    {
        "id": "pieceContainer_1",
        "parent_id": "board_0",
        "positions": [{
            "x": 5,
            "y": 10,
            "allowedPieces": [{
                "id": "peg_1", 
                "players": [0]
            }, ...]
        }, ...]
    }

## Events
* [default events](elements-default-events)

## Methods
_none_

## Can be attached to
* [board](elements-board)  
* [tile](elements-tile)  
* [card](elements-card)  
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedRowContainer](elements-splittedRowContainer)  
* [splittedColumnContainer](elements-splittedColumnContainer)  