# card.permissionsChanged
## Definition for backend
    {
        "action": "event",
        "data": {
            "event": "card.permissionsChanged",
            "id": "foobar",
            "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side 
            "clickableFor": [0],           //players who may do a click action
            "canBeAttachedTo": [{
                "containerId": "cardList_1",
                "order": 5,
                "byPlayers": [0]
            }, ...]
        }
    }

## Definition for frontend
    {
        "action": "event",
        "data": {
            "event": "card.permissionsChanged",
            "id": "foobar",
            "frontImage": "images/foobar.png" //will be null if the player is not allowed to see it
            "clickable": true
            "canBeAttachedTo": [{
                "containerId": "cardList_1",
                "order": 5
            }, ...]
        }
    }