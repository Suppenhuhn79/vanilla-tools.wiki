# htmlBuilder namespace


### adjust (element, anchorElement, adjustment)
* `element <HTMLElement>` element to be adjusted
* `anchorElement <HTMLElement>` reference element to adjust at
* `adjustment <String>` adjustment definition, default `"below bottom, start left"`

Adjusts an element to the bounding rect of another element. The adjustment definition is given in natural words that are
* for the horizontal adjustment: *start* / *end* , *left* / *center* / *right*
* for the vertical adjustment: *top* / *bottom* , *above* / *middle / *below*

No return value.


### clear (element)

* `element <HTMLElement>`

Removes all child nodes of the `element`.

No return value.


### dataFromElements (object, elementRoot)


### dataToElements (object, elementRoot)


### newElement (nodeDefinition, ...attributes)


### removeNodesByQuerySelectors (querySelectors, rootNode = document)


### removeClasses (classes, rootNode = document)
