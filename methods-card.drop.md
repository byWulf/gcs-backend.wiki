# Methods: card.drop
## Description
Only if the card is configured to be dropped to the given container to the given order by the player, the method call is forwarded to the game.
## Definition
    {
        "action": "elementMethod",
        "player": 4,                  //playerIndex, who did this action
        "method": "card.drop",
        "elementId": "card_1",
        "containerId": "pieceContainer_5",
        "order": 12
    }