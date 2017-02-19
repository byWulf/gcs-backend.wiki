# Elements: splittedContainer_v1
## Description
You can split a container into several distinct containers with this element.

Later you can use each splitted part to attach elements to this new container part.

## Definition for use as parent
    {
        ...
        "parent": {
            "id": "foobar",         //id of this element
            "data": {
                "x": 1,             //column index
                "y": 2              //row index
            }
        }
        ...
    }

## Definition for backend and frontend
    {
        "rows": [0.9, 0.1],                      //specify, how many rows and how big they should be
        "columns": [0.33, 0.34, 0.33]            //specify, how many columns and how big they should be
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  