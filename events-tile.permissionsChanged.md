# tile.permissionsChanged
## Definition for backend
    {
        "action": "event",
        "data": {
            "event": "tile.permissionsChanged",
            "id": "foobar",
            "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side (otherwise
                                          //won't be transfered to the frontend)
            "clickableFor": [0],          //players who may do a click action
            "canBeAttachedTo": [{
                "containerId": "matrixContainer_1", 
                "x": -1,
                "y": 5,
                "rotations": [0, 90, 270],                //only in these rotations it may be dropped
                "byPlayers": [0]                          //playerIndices who may move this piece
            }, ...]
        }
    }

## Definition for frontend
    {
        "action": "event",
        "data": {
            "event": "tile.permissionsChanged",
            "id": "foobar",
            "frontImage": "images/foobar.png",
            "clickable": true,          
            "canBeAttachedTo": [{
                "containerId": "matrixContainer_1", 
                "x": -1,
                "y": 5,
                "rotations": [0, 90, 270]                //only in these rotations it may be dropped
            }, ...]
        }
    }