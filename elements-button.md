# Elements: button
## Description
Use this for many game interactions (f.e. "I'm done with my turn").

## Definition
    {
        "id": "button_1",             //Use any id for identification
        "type": "button",
        "version": "1.0.0",
        "parent_id": "playerContainer_0",
        "size": 1.5,                  //factor of the original size
        "x": 0.5,                     //0 = container center, -1 = left container border, 1 = right container border
        "y": 0.5,                     //0 = container center, -1 = top container border, 1 = bottom container border
        "label": "Some action",
        "fontColor": "#ffffff",
        "backgroundColor": "#ff0000"
    }

## Events
* [default events](events-elements-default)

## Methods
* button.clicked

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [packageContainer](elements-packageContainer)  
* [splittedRowContainer](elements-splittedRowContainer)  
* [splittedColumnContainer](elements-splittedColumnContainer)  