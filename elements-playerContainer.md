# Elements: playerContainer
## Description
This is always existing and doesn't have to be created. The playerContainers are automatically arranged according to the player count (so for 2 players, there is only one container at the bottom and one at the top). It also displays the own playerContainer always at the bottom, no matter what index the player has.

![roundTableContainer.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/roundTableContainer.png)

## Definition for use as parent
    {
        ...
        "parent": {
            "id": "playerContainer", 
            "data": {
                "index": 1             //Second player
            }
        }
        ...
    }

## Definition
_none_

## Events
_none_

## Methods
_none_

## Can be attached to
_none_