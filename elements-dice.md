# Elements: dice
## Description
The following forms are currently implemented:
### coin
2 sides

### tetrahedron
4 sides

### cube
6 sides

### octahedron
8 sides

### pentagonal trapezohedron
10 sides

### dodecahedron
12 sides

### icosahedron
20 sides

## Definition
    {
        "id": "dice_1",             //Use any id for identification
        "type": "dice",
        "version": "1.0.0",
        "parent_id": "centerContainer",
        "form": "cube",
        "sides": [                    //optional, use it for using own display values instead of the default ones
            "image/diceSide1.png", 
            "image/diceSide2.png", 
            "image/diceSide3.png", 
            "image/diceSide4.png", 
            "image/diceSide5.png", 
            "image/diceSide6.png"
        ],
        "sideUp": 3,
        "canBeRolledBy": [0] //playerIndices, who can currently rollt his dice
    }

## Events
* [default events](events-elements-default)
* dice.rolled (fromSide, toSide, duration)

## Methods
* dice.roll

## Can be attached to
* [packageContainer](elements-packageContainer)  
* [centerContainer](elements-centerContainer)  
* [playerContainer](elements-playerContainer)  
* [splittedRowContainer](elements-splittedRowContainer)  
* [splittedColumnContainer](elements-splittedColumnContainer)  