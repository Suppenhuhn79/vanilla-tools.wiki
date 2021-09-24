# Class MenuBox

Provides popup-menus.

***

## Static members

```js
	static EVENT_ID = "menubox";
	static instances = {};
	static hideAll(exceptFor = "")
	static onMenuItemClick(clickEvent)
```

### HideAll()
Hides all menuboxes. This is called whenever
(i) a menubox is popped up via `popup()` or `popupAt()` or
(ii) a menubox item (if the menubox is not _multiselect_) or button is clicked.

No return value.

### OnMenuItemClick(event)
* event \<MouseEvent>

This ist triggered whenever a menubox item or button is clicked. On _multiselect_ menuboxes it selects/unselects the clicked item. On non-_multiselect_ menuboxes it fires a "menubox" CustomEvent.

You should not use this.

No return value.

## Interface

### _Fields_
* `id` \<String> identifier of the menubox
* `htmlEmement` \<HTMLDivElement> element containing the menubox HTML

### constructor(id, menuJson, eventHandler, _parentMenubox)
* id \<String> identifier of that menubox.
* menuJson \<JSON> with a simple menu definiton or \<Array> with complex menu definition. See [Menu Defintion](https://github.com/Suppenhuhn79/vanilla-tools/wiki/menubox.js-%7C-Menu-Definition)

### buildMenuItems(menuItems)
* menuItems \<JSON> with a simple menu definiton or \<Array> with complex menu items definition. See [Menu Defintion](https://github.com/Suppenhuhn79/vanilla-tools/wiki/menubox.js-%7C-Menu-Definition)

Menu items are build when constructing a new instance. If you need to modify the items afterwards, here's the function.

No return value.

### selectItem(itemKey, beSelected)
* itemKey \<String> key of the menu item to be selected/unselected
* beSelected \<Boolean> whether the item shall be selected (`true`) or unselected (`false`), default `true`

Selectes/unselects a menubox item. For this the node in the `htmlElement` gets the "selected" class.

No return value.

### popup(event, context)
* event \<MouseEvent> representing the recent mouse click
* context \<String> optional context for the popped up menubox (e.g. table cell coordinates), default `null`

Pops up the menubox at the coordinates of the `event`. Use this to pop up the menubox at the mouse pointer position.

Forwards to `popupAt()`.

### popupAt(topPosition, leftPosition, context, event)
* topPosition \<Number>
* leftPosition \<Number>
* context \<String> optional context for the popped up menubox (e.g. table cell coordinates), default `null`
* event \<MouseEvent> optional recent mouse event, default `null`; if given, event propagation is stopped

Pops up the menubox at the given top and left position. Use this to pop up the menubox at a specific position, e.g. adjacent to an element.

Firstof all visible menuboxes are closed.

No return value.
