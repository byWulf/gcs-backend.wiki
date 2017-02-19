# Elements: matrixContainer_v1
## Description
In a matrix container, you can attach tile elements in a dynamic matrix. That container is scrollable and can be expanded limitless.

There are different types:
### Square
![matrixContainer_square.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_square.png)
### Hexagonal
![matrixContainer_hexagonal.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_hexagonal.png)
### Triangular
![matrixContainer_triangular.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_triangular.png)

## Definition for use as parent
    {
        ...
        "parent": {
            "id": "foobar",         //id of this element
            "data": {
                "x": -1,          
                "y": 2          
            }
        }
        ...
    }

## Definition for backend and frontend
    {
        "tileForm": "square" //square, hexagonal, triangular
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  

## Methods
_none_

## Can be attached to
[centerContainer](elements-centerContainer)  
[playerContainer](elements-playerContainer)  
[splittedContainer](elements-splittedContainer)  