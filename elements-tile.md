# Elements: tile
## Description
TODO

## Definition
    {
        "id": "tile_1",               //Use any id for identification
        "type": "tile",
        "version": "1.0.0",
        "parent_id": "matrixContainer_0_-2_3", //matrixContainerId_x_y
        "frontImage": "images/foobar.png", 
        "backImage": "images/card.png", 
        "side": "front",              //front, back
        "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side (otherwise
                                      //won't be transfered to the frontend)
        "rotation": 90
    }

## Events
* [default events](events-elements-default)

## Methods
_none_

## Can be attached to
* [packageContainer](elements-packageContainer)
* [matrixContainer](elements-matrixContainer)