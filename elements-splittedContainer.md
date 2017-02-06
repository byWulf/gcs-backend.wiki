# Elements: splittedContainer
## Description
You can split a container into several distinct containers with this element.

Later you can use containerId_rowIndex_columnIndex (f.e. `"splittedContainer_1_0_1"`) as containerId to attach elements to this new container part.

## Definition for backend and frontend
    {
        "id": "splittedContainer_1",             //Use any id for identification
        "type": "splittedContainer_v1",
        "parent_id": "centerContainer",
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