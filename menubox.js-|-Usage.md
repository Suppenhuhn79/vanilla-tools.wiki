usage:
HTML:
<div onclick="myMenu.popup(event);">...</div>
JS:
let myMenu = new Menubox( "menu1", { "itemKey1": "itemText1", "itemKey2": "itemText2", "separatorKey1": null, "itemKey3": "itemText3" } );

let myMenu = new Menubox( "menu1", { "title": "menuTitle", "multiselect": true, "buttons": [ { "key": "buttonKey1", "text": "buttonText1" } , "items": [ { "key": "buttonKey2", "text": "buttonText2" } ], "items": [ { "key": "itemKey1", "text": "itemText1", "selected": true }, { "key": "itemKey2", "text": "itemText2", "selected": false }, { "separator": true } ] } );

window.addEventListener("menubox", menuboxEvent);
function menuboxEvent(evt)
{
console.log("menuboxEvent:", evt.detail.menuId, evt.detail.itemKey);
};
