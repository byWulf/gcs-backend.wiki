# Elements: cardStackContainer
## Description
A stack of cards in different appearances:
### ordered
Cards will be displayed in a clean stack.

### messy
Cards will be displayed with little position differences.

### random
Cards will be displayed shattered (f.e. discard stack).

## Definition
    {
        "id": "cardStackContainer_1",             //Use any id for identification
        "type": "cardStackContainer",
        "version": "1.0.0",
        "parent_id": "centerContainer",
        "type": "ordered"
    }

## Events
* [default events](events-elements-default)

## Methods
_none_

## Can be attached to
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedContainer](elements-splittedContainer)  
* [board](elements-board)  