# Elements: piece
## Description
TODO

## Definition
    {
        "id": "piece_1",                           //Use any id for identification
        "type": "piece",
        "version": "1.0.0",
        "parent_id": "pieceContainer_1_12",        //containerId_positionIndex
        "image": "images/piece.png",
        "model": "models/piece.pbj",
        "canBeAttachedTo": [{
            "containerId": "pieceContainer_1_11",  //containerId_positionIndex
            "byPlayers": [0]                       //playerIndices who may move this piece
        }, ...]
    }

## Events
* [default events](events-elements-default)

## Methods
* piece.drop (toContainerId, positionIndex)

## Can be attached to
* [packageContainer](elements-packageContainer)  
* [pieceContainer](elements-pieceContainer)  