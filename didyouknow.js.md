# Class DidYouKnow

Holds hints and renders them on a page element.

***

## Interface

### _Fields_

* `presentationNode` \<HTMLElement> document element where a hint is rendered on.
* `hints` \<Array> string-array of hints.
* `currentHintIndex` \<Number> index of the `hints`-array item that is currently rendered.

### constructor(presentationNode, didYouKnows)
* `presentationNode` \<HTMLElement> element where a hint shall be renderend on
* `didYouKnows` \<Array of Strings> hint texts

### printRandomHint()
Renders a random item of the `hints`-array on the `presentationNode` element. For this the `innerHTML` of the node is set to the hint-string. (This means, hints may contain HTML tags such as `<b>` or `<i>`.

No return value.

### printNextHint()
Increases the `currentHintIndex` by one, renders the corresponding item of the `hints`-array on the `presentationNode` element.

No return value.
