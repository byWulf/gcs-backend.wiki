# card.permissionsChanged
## Definition
    {
        "action": "elementEvent",
        "event": "card.permissionsChanged",
        "elementId": "foobar",
        "frontVisibleFor": [0,1,3],   //player indizes, who may knwo the front side 
        "clickableFor": [0]           //players who may do a click action
        "canBeAttachedTo": [{
            "containerId": "cardList_1",
            "order": 5,
            "byPlayers": [0]
        }, ...]
    }