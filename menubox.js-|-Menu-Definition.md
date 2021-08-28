# Menu definitions

Depending on your need for just a simple menu with some items or a more complex menu with multi select capatibility, custom rendered items and alike, you can use a simple or a complex menu definition structure.

## Simple menu definition
With the simple menu definition you just set a key and a label for your menu items. For a separator, the label is `null`.
```json
{
  "menuItemKey1": "menuItemText1",
  "menuItemKey2": "menuItemText2",
  "seperator1": null,
  "menuItemKeyN": "menuItemTextN"
}
```

## Complex menu definition
With the complex menu definition you can give your menu a title, a specific CSS-class, buttons and much more.
```javascript
{
  "title": "menuTitle",
  "css": "popupmenu",
  "multiselect": true,
  "adjust": {
    "height": [ "0px", "auto" ]
  },
  "buttons": [
    {
      "key": "buttonKey",
      "label": "buttonText"
    }
  ],
  "items": [
    {
      "key": "menuItemKey1",
      "label": "menuItemText1",
      "selected": true
    },
    {
      "separator": {}
    },
    {
      "key": "menuItemKeyN",
      "label": "menuItemTextN",
      "onclick": (clickEvent) => console.log(clickEvent)
    }
  ]
}
```

`title` (String) gives the menu a title (optional)

`css` (String) sets a specific CSS-classes (separate by space) for this MenuBox-instance (optional)

`multiselect` (Boolean) sets whether multiple items can be selected or not. _Multiselect_ menuboxes do not automatically close when an item is selected, but they toggle the "selected"-status of the item. You will need at least one button to confim selection and close _multiselect_ menuboxes.

`adjust` (optional)

`buttons` (Array) buttons for the menu (optional, but strongly recommended for _multiselect_ menuboxes)

`items` (Array) menu items.
* `key` and `label` (String) set the menu item key and label as in the simple menu definition
* `selected` (Boolean) sets the selection status (optional, default `false`)
* `enabled` (Boolean) sets whether the item can be selected or not
* `icon` (String) URL to an image representing the items icon
* `iconFontAwesome` (String)
* `submenu` (Object) another menu-items definition that will be a submenu of this item
