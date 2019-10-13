# Elements: money_v1
## Description
If you have some kind of currency were multiple "sizes" are available and can be exchanged whenever needed, this element is the right one.

## Definition for backend
    {
        "sizes": { //Define, how every size should be displayed
            1: {
                "frontImage": "images/coin_1_front.png",
                "backImage": "images/coin_1_back.png",
                "model": "models/coin_1.obj",
                "width": 1.5,
                "height": 1.5,
                "depth": 0.1
            },
            2: { ... },
            5: { ... },
            ....
        },
        "value": 13,
    }

## Definition for frontend
    {
        "order": 5, 
        "frontImage": "images/foobar.png", //will be null if the player is not allowed to see the front
        "backImage": "images/card.png", 
        "side": "front",              //"front", "back"
        "rotation": 0,                //for turning the card on the side, use f.e. 90
        "clickable": true,          
        "canBeAttachedTo": [{
            "containerId": "cardList1",
            "order": 5
        }, ...]
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
* [card.click](methods-card.click)
* [card.drop](methods-card.drop)

## Can be attached to
* [packageContainer](elements-packageContainer)