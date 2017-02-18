# information.error
## Definition for backend
    {
        "action": "event",
        "data": {
            "event": "information.error",
            "message": "This move was not allowed.",
            "toPlayers": [0]
        }
    }

## Definition for frontend
Only the specificied players will receive this event.

    {
        "action": "event",
        "data": {
            "event": "information.error",
            "message": "This move was not allowed."
        }
    }