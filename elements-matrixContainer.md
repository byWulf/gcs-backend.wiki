# Elements: matrixContainer
## Description
In a matrix container, you can attach tile elements in a dynamic matrix. That container is scrollable and can be expanded limitless.

There are different types:
### Square
![matrixContainer_square.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_square.png)
### Hexagonal
![matrixContainer_hexagonal.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_hexagonal.png)
### Triangular
![matrixContainer_triangular.png](https://github.com/byWulf/gcs-backend/blob/master/wiki/elements/matrixContainer_triangular.png)

## Definition
    {
        "id": "matrixContainer_1",
        "type": "matrixContainer_v1",
        "parent_id": "roundTableContainer_1_playerContainer_0",
        "tileSize": 5,
        "tileForm": "square" //square, hexagonal, triangular
    }

## Events
* [element.added](events-element.added)  
* [element.removed](events-element.removed)  
* [element.moved](events-element.moved)  
* matrixContainer.scrollTo
  * x
  * y

## Methods
_none_

## Can be attached to
[centerContainer](elements-centerContainer)  
[playerContainer](elements-playerContainer)  
[splittedContainer](elements-splittedContainer)  