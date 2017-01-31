# Elements: roundTableContainer
## Description
This is the default master container. It has a centerContainer for boards etc, and around there is a playerContainer for each player participating in the game.

![roundTableContainer.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/roundTableContainer.png)

It arranges the playerContainers automatically according to the player count (so for 2 players, there is only one container at the bottom and one at the top).  

It also displays the own playerContainer at the bottom, no matter what index the player has.

## Definition
    {
        "id": "roundTableContainer_1",
        "playerCount": 5
    }

## Events
* [default events](elements-default-events)

## Methods
_none_

## Can be attached to
_none_