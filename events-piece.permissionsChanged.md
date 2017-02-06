# piece.permissionsChanged
## Definition
    {
        "action": "elementEvent",
        "event": "piece.permissionsChanged",
        "elementId": "foobar",
        "clickableFor": [0]                        //players who may do a click action
        "canBeAttachedTo": [{
            "containerId": "pieceContainer_1",
            "index": 5,                            //Index of the field in the pieceContainer
            "byPlayers": [0]                       //playerIndices who may move this piece
        }, ...]
    }