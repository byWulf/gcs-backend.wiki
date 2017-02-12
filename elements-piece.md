# Elements: piece
## Description
TODO

## Definition for backend
    {
        "id": "piece_1",                           //Use any id for identification
        "type": "piece_v1",
        "parent_id": "pieceContainer_1_12",        //containerId_positionIndex
        "image": "images/piece.png",
        "model": "models/piece.pbj",
        "clickableFor": [0]                        //players who may do a click action
        "canBeAttachedTo": [{
            "containerId": "pieceContainer_1",
            "index": 5,                            //Index of the field in the pieceContainer
            "byPlayers": [0]                       //playerIndices who may move this piece
        }, ...]
    }

## Definition for frontend
    {
        "id": "piece_1",                           //Use any id for identification
        "type": "piece_v1",
        "parent_id": "pieceContainer_1_12",        //containerId_positionIndex
        "image": "images/piece.png",
        "model": "models/piece.pbj",
        "clickable": true,                     
        "canBeAttachedTo": [{
            "containerId": "pieceContainer_1",
            "index": 5                            //Index of the field in the pieceContainer
        }, ...]
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* [piece.permissionsChanged](events-piece.permissionsChanged)  

## Methods
* [piece.click](methods-piece.click)
* [piece.drop](methods-piece.drop)

## Can be attached to
* [packageContainer](elements-packageContainer)  
* [pieceContainer](elements-pieceContainer)  