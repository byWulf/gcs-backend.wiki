# Elements: card
## Description
TODO

## Definition
    {
        "id": "object_1",
        "parent_id": "cardFan_0",
        "order": 5, //cards in the container will be ordered by this value (highest is the topmost / rightmost card)
        "frontImage": "images/foobar.png", 
        "backImage": "images/card.png", 
        "side": "front",              //front, back
        "frontVisibleFor": [0,1,3]    //player indizes, who may knwo the front side (otherwise
                                      //won't be transfered to the frontend)
    }

## Events
* [default events](events-elements-default)

## Methods
_none_

## Can be attached to
* [packageContainer](elements-packageContainer)
* [cardListContainer](elements-cardListContainer)
* [cardStackContainer](elements-cardStackContainer)
* [cardFanContainer](elements-cardFanContainer)