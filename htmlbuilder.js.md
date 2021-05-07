# htmlBuilder namespace


### adjust (element, anchorElement, adjustment)
* `element <HTMLElement>` element to be adjusted
* `anchorElement <HTMLElement>` reference element to adjust at
* `adjustment <String>` adjustment definition, default `"below bottom, start left"`

Adjusts an element to the bounding rect of another element. The adjustment definition is given in natural words that are
* for the horizontal adjustment: *start* | *end* , *left* | *center* | *right*
* for the vertical adjustment: *above*  |*below* , *top* | *middle* | *bottom*

No return value.


### clear (element)

* `element <HTMLElement>`

Removes all child nodes of the `element`.

No return value.


### dataFromElements (object, elementRoot)


### dataToElements (object, elementRoot)


### newElement (nodeDefinition, ...attributes)

* `nodeDefinition <String>` definition of the new node as a kind of queryselector (`tagName` `#id` `.class` where id and class are optional and you may dafine multiple classes).
* `...attributes <String|Number|Object|HTMLElement>` attributes or content of the new element.

Creates a new HTML element of the given tag with attributes and/or content.
> Example:
> ```
> htmlBuilder.newElement("a", { "href": "https://github.com" }, "go to github.com");
> ```
Returns a `HTMLElement`of the specific type.


### removeNodesByQuerySelectors (querySelectors, rootNode = document)


### removeClasses (classes, rootNode = document)
