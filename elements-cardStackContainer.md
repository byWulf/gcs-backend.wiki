# Elements: cardStackContainer
## Description
A stack of cards in different appearances.
### ordered
Cards will be displayed in a clean stack.

### messy
Cards will be displayed with little position differences.

### random
Cards will be displayed shattered (f.e. discard stack). 

## Definition for backend and frontend
    {
        "id": "cardStackContainer_1",             //Use any id for identification
        "type": "cardStackContainer_v1",
        "parent_id": "centerContainer",
        "type": "ordered"
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* [cardStackContainer.shuffled](events-cardStackContainer.shuffled)

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  
* [board](elements-board)  