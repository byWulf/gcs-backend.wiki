# Elements: button_v1
## Description
Use this for many game interactions (f.e. "I'm done with my turn").

## Definition for backend
    {
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "label": "Some action",
        "clickableFor": [0],
        "visibleFor": [0]
    }

## Definition for frontend
    {
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "label": "Some action",
        "clickable": true,
        "visible": true
    }


## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [button.permissionsChanged](events-button.permissionsChanged)  

## Methods
* [button.click](methods-button.click)

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [packageContainer](elements-packageContainer)  
* [splittedContainer](elements-splittedContainer)  