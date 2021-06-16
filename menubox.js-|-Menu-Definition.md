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

`title` gives the menu a title (optional)

`css` sets a specific CSS-classes (separate by space) for this MenuBox-instance (optional)

`multiselect` sets whether multiple items can be selected or not. _Multiselect_ menuboxes do not automatically close when an item is selected, but they toggle the "selected"-status of the item. You will need at least one button to confim selection and close _multiselect_ menuboxes.

`adjust` (optional)

`buttons` array of buttons for the menu (optional, but required for _multiselect_ menuboxes)

`items` array of menu items.
* `key` and `label` set the menu item key and label as in the simple menu definition
* `selected` sets the selection status (optional, default `false`)
