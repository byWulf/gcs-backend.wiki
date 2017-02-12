# Elements: tile
## Description
TODO

## Definition for backend
    {
        "id": "tile_1",               //Use any id for identification
        "type": "tile_v1",
        "parent_id": "matrixContainer_0_-2_3", //matrixContainerId_x_y
        "frontImage": "images/foobar.png", 
        "backImage": "images/card.png", 
        "side": "front",              //front, back
        "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side (otherwise
                                      //won't be transfered to the frontend)
        "rotation": 90,
        "clickableFor": [0],          //players who may do a click action
        "canBeAttachedTo": [{
            "containerId": "matrixContainer_1", 
            "x": -1,
            "y": 5,
            "rotations": [0, 90, 270],                //only in these rotations it may be dropped
            "byPlayers": [0]                          //playerIndices who may move this piece
        }, ...]
    }

## Definition for frontend
    {
        "id": "tile_1",               //Use any id for identification
        "type": "tile_v1",
        "parent_id": "matrixContainer_0_-2_3", //matrixContainerId_x_y
        "frontImage": "images/foobar.png", //will be null if the player is not allowed to see it
        "backImage": "images/card.png", 
        "side": "front",              //front, back
        "rotation": 90,
        "clickable": true,          
        "canBeAttachedTo": [{
            "containerId": "matrixContainer_1", 
            "x": -1,
            "y": 5,
            "rotations": [0, 90, 270]                //only in these rotations it may be dropped
        }, ...]
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* [tile.sideChanged](events-tile.sideChanged)  
* [tile.rotationChanged](events-tile.rotationChanged)  
* [tile.permissionsChanged](events-tile.permissionsChanged)  

## Methods
* tile.click
* tile.drop (containerId, x, y, rotation)

## Can be attached to
* [packageContainer](elements-packageContainer)
* [matrixContainer](elements-matrixContainer)