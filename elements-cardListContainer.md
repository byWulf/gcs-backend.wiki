# Elements: cardListContainer
## Description
A flat list of cards lying on the table.

## Definition for backend and frontend
    {
        "id": "cardListContainer_1",             //Use any id for identification
        "type": "cardListContainer_v1",
        "parent_id": "centerContainer",
        "cardsPerRow": 2,                        //0 for all cards in one row
        "maxRows": 3                             //min. 1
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
* [board](elements-board)  