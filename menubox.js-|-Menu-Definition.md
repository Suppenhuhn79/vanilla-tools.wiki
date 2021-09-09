# Menu definitions

Depending on your need for just a simple menu with some items or a more complex menu with multi select capatibility, custom rendered items and alike, you can use a simple or a complex menu definition structure.

## Simple menu definition
With the simple menu definition you just set a key and a label for your menu items. For a separator, the label is `null`.
```javascript
{
  menuItemKey1: "menuItemText1",
  menuItemKey2: "menuItemText2",
  seperator1: null,
  menuItemKeyN: "menuItemTextN"
}
```

## Complex menu definition
With the complex menu definition you can give your menu a title, a specific CSS-class, buttons and much more.
```javascript
{
  title: "menuTitle",
  css: "popupmenu",
  multiselect: true,
  adjust: {
    height: [ "0px", "auto" ]
  },
  items: [ ... ],
  buttons: [ ... ]
}
```

`title` (String, optional) gives the menu a title; default `null`

`css` (String, optional) sets a specific CSS-classes (separate by space) for this Menubox-instance; default `null`

`multiselect` (Boolean, optional) sets whether multiple items can be selected or not. _Multiselect_ menuboxes do not automatically close when an item is selected, but they toggle the "selected"-status of the item. You will need at least one button to confim selection and close _multiselect_ menuboxes. Default `false`

`adjust` (optional) CSS properties used for transistion between hidden and visible state

`buttons` (Array, optional) buttons for the menu. Strongly recommended for _multiselect_ menuboxes. Default `[]`. Details see below.

`items` (Array) menu items. Details see below.

### Items


* `key` and `label` (String, required) set the menu item key and label as in the simple menu definition
* `selected` (Boolean, optional) sets the selection status, default `false`
* `enabled` (Boolean, optional) sets whether the item can be selected or not, default `true`
* `href` (String, optional) 
* `html` (HTMLElement, optional)
* `icon` (String, optional) URL to an image representing the items icon, default `null`
* `iconFontAwesome` (String, optional)
* `submenu` (Object, optional) another menu-items definition that will be a submenu of this item
```javascript
items: [
  {
    key: "menuItemKey1",
    label: "menuItemText1",
    selected: true
  },
  {
    separator": {}
  },
  {
    key: "menuItemKeyN",
    label: "menuItemTextN",
    onclick: (clickEvent) => console.log(clickEvent)
  }
]
```

### Buttons
```javascript
buttons: [
  {
    key: "buttonKey",
    label: "buttonText"
  }
]
```
