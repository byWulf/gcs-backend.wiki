# Methods: piece.drop
## Description
Only if the card is configured to be dropped to the given container to the given index by the player, the method call is forwarded to the game.
## Definition
    {
        "action": "elementMethod",
        "player": 4,                  //playerIndex, who did this action
        "method": "piece.drop",
        "elementId": "piece_1",
        "containerId": "pieceContainer_5",
        "index": 12
    }