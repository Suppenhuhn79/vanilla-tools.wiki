# Class DidYouKnow

Holds hints and renders them on a page element.

***

## Interface

### presentationNode \<HTMLElement>
Document element where a hint is rendered on, set as innerHTML.

### hints \<Array>
String-array of hints.

### currentHintIndex \<Number>
Index of the `hints`-array item that is currently rendered.

### constructor()
* presentationNode \<HTMLElement> 
* didYouKnows \<Array> optional, default `[]`

### printRandomHint()
* (no arguments)

Renders a random item of the `hints`-array on the `presentationNode` element.

### printNextHint()
* (no arguments)

Increases the `currentHintIndex` by one, renders the corresponding item of the `hints`-array on the `presentationNode` element.
