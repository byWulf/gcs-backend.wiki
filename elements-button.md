# Elements: object
## Description
If you want to display some kind of non-interactive object, you can use this element. It just displays an image (or model in 3d-frontends).

## Definition
    {
        "id": "button_1",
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
* button.clicked: When the button is clicked, this event is emitted to the game, so it can react to this action (f.e. "I'm done with my turn")

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [packageContainer](elements-packageContainer)  
* [splittedRowContainer](elements-splittedRowContainer)  
* [splittedColumnContainer](elements-splittedColumnContainer)  