# Menu definitions

Depending on your need for just a simple menu with some items or a more complex menu with multi select capatibility, custom rendered items and alike, you can use a simple or a complex menu definition structure.

## Simple menu definition
With the simple menu definition you just set a key and a text for your menu items. For a separator, the text is `null`.
```json
{
  "menuItemKey1": "menuItemText1",
  "menuItemKey2": "menuItemText2",
  "seperator1": null,
  ...
  "menuItemKeyN": "menuItemTextN"
}
```

## Complex menu definition
With the complex menu definition you can give your menu a title, a specific CSS-class, buttons and much more.
```json
{
  "title": "menuTitle",
  "class": "popupmenu",
  "multiselect": true,
  "buttons": [
    {
      "key": "buttonKey",
      "text": "buttonText"
    }
  ],
  "items": [
    {
      "key": "menuItemKey",
      "text": "menuItemText",
      "selected": true,
      "postrender": function(<HTMLDivElement>)
    },
    {
      "separator": true
    }
  ]
}
```
`title` gives the menu a title (optional)

`class` sets a specific CSS-class for this MenuBox-instance (optional)

`multiselect` sets whether multiple items can be selected or not. _Multiselect_ menuboxes do not automatically close when an item is selected, but they toggle the "selected"-status of the item. You will need at least one button to confim selection and close _multiselect_ menuboxes.

`buttons` array of buttons for the menu (optional, but required for _multiselect_ menuboxes)

`items` array of menu items.
* `key` and `text` set the menu item key and text as in the simple menu definition
* `selected` sets the selection status (optional, default `false`)
* `postrender` this function will be called after the menu item HTML element is created (optional, if this specific menu item needs a special treatment)
