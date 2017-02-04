# Elements: cardStackContainer
## Description
A stack of cards in different appearances. You can define, if the cards should lie down upside down (the players will not know the cards) or upside up (the players will know the cards and the order).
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
        "type": "ordered",
        "side": "back"                            //"back", "front"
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