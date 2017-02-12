# Elements: button
## Description
Use this for many game interactions (f.e. "I'm done with my turn").

## Definition for backend
    {
        "id": "button_1",             //Use any id for identification
        "type": "button_v1",
        "parent_id": "playerContainer_0",
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "label": "Some action",
        "clickableFor": [0],
        "visibleFor": [0]
    }

## Definition for frontend
    {
        "id": "button_1",             //Use any id for identification
        "type": "button_v1",
        "parent_id": "playerContainer_0",
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "label": "Some action",
        "clickable": true
    }


## Events from game to backend
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [button.permissionsChanged](events-button.permissionsChanged)  

## Methods from backend to game
* [button.click](methods-button.click)

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [packageContainer](elements-packageContainer)  
* [splittedContainer](elements-splittedContainer)  