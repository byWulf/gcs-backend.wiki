# Elements: card
## Description
TODO

## Definition for backend
    {
        "id": "card_1",               //Use any id for identification
        "type": "card_v1",
        "parent_id": "cardFan_0",
        "order": 5, //cards in the container will be ordered by this value (highest is the topmost / rightmost card)
        "frontImage": "images/foobar.png", 
        "backImage": "images/card.png", 
        "side": "front",              //"front", "back"
        "rotation": 0,                //for turning the card on the side, use f.e. 90
        "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side 
        "clickableFor": [0]           //players who may do a click action
        "canBeAttachedTo": [{
            "containerId": "cardList_1",
            "order": 5,
            "byPlayers": [0]
        }, ...]
    }

## Definition for frontend
    {
        "id": "card_1",               //Use any id for identification
        "type": "card_v1",
        "parent_id": "cardFan_0",
        "order": 5, 
        "frontImage": "images/foobar.png", //will be null if the player is not allowed to see the front
        "backImage": "images/card.png", 
        "side": "front",              //"front", "back"
        "rotation": 0,                //for turning the card on the side, use f.e. 90
        "clickable": true,          
        "canBeAttachedTo": [{
            "containerId": "cardList_1",
            "order": 5
        }, ...]
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* [card.sideChanged](events-card.sideChanged)  
* [card.rotationChanged](events-card.rotationChanged)  
* [card.orderChanged](events-card.orderChanged)  
* [card.permissionsChanged](events-card.permissionsChanged)  

## Methods
* [card.click](methods-card.click)
* [card.drop](methods-card.drop)

## Can be attached to
* [packageContainer](elements-packageContainer)
* [cardListContainer](elements-cardListContainer)
* [cardStackContainer](elements-cardStackContainer)
* [cardFanContainer](elements-cardFanContainer)