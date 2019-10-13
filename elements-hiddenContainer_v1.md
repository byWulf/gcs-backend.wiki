# Elements: hiddenContainer_v1
## Description
For elements no or not every player must see, you can wrap them into this hidden container. 

Define, who may see the child elements. Only these players will get information about it.

## Definition for use as parent
    {
        ...
        "parent": {
            "id": "foobar",         //id of this element
        }
        ...
    }

## Definition for backend and frontend
    {
        "visibleFor": [0]                        //PlayerIndices, who may see the child elements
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