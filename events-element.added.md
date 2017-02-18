# element.added
## Definition
    {
        "action": "event",
        "data": {
            "event": "element.added",
            "id": "foobar",         //Used to identify the element in later events and method calls. Must not contain _
            "type": "tile_v1",      //As stated on the element page
            "parent_id": "centerContainer",
            "element": {
                ... (see element definition)
            }
        }
    }