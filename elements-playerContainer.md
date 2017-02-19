# Elements: playerContainer
## Description
This is always existing and doesn't have to be created. The playerContainers are automatically arranged according to the player count (so for 2 players, there is only one container at the bottom and one at the top). It also displays the own playerContainer always at the bottom, no matter what index the player has.

![roundTableContainer.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/roundTableContainer.png)

If you want to attach elements to a playerContainer, use "playerContainer" as the id and `{"index": x}` as data, where `x` is the index of the player (f.e. `"parent": {"id": "playerContainer", "data": {"index": 3}}` for the fourth player).

## Definition
_none_

## Events
_none_

## Methods
_none_

## Can be attached to
_none_