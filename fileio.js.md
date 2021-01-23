# fileIo namespace

Functions for fetching or providing files.

***

### offerFileToClient(filename, data)
* filename \<String> name of the file to be created. Invalid charactes (not `A-Z` `0-9` `-` `_` `.` and whitespace) will be removed.
* data \<Object> files content

Generates a file (plain text) and pops up a "download file" dialog in the users browser, so the user can save the `data` to his device.

### requestClientFile(clickEvent, callback)
* clickEvent \<MouseEvent>
* callback \<Function>()

### fetchServerFile(url, callback, autoRecognizeDataType = true)
* url \<String>
* callback \<Function>(url, result, error)

* autoRecognizeDataType \<Boolean> optional, default `true`
