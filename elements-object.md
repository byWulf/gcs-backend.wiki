# Elements: object
## Description
If you want to display some kind of non-interactive object, you can use this element. It just displays an image (or model in 3d-frontends).

## Definition for backend and frontend
    {
        "id": "object_1",             //Use any id for identification
        "type": "object_v1",
        "parent_id": "board_0",
        "image": "images/foobar.png", //for 2d-frontends
        "model": "models/foobar.obj", //for 3d-frontends
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "rotation": 90                //in degree
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* [object.positionChanged](events-object.positionChanged)

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [packageContainer](elements-packageContainer)  
* [splittedContainer](elements-splittedContainer)  
* [board](elements-board)  