# Elements: card
## Description
TODO

## Definition
    {
        "id": "card_1",               //Use any id for identification
        "type": "card",
        "version": "1.0.0",
        "parent_id": "cardFan_0",
        "order": 5, //cards in the container will be ordered by this value (highest is the topmost / rightmost card)
        "frontImage": "images/foobar.png", 
        "backImage": "images/card.png", 
        "side": "front",              //only for cardListContainer; "front", "back"
        "rotation": 0,                //only for cardListContainer; for turning the card on the side, use f.e. 90
        "frontVisibleFor": [0,1,3]    //only for cardListContainer; player indizes, who may knwo the front side 
    }

## Events
* [default events](events-elements-default)

## Methods
* card.clicked

## Can be attached to
* [packageContainer](elements-packageContainer)
* [cardListContainer](elements-cardListContainer)
* [cardStackContainer](elements-cardStackContainer)
* [cardFanContainer](elements-cardFanContainer)