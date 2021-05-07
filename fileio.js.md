# fileIo namespace

Functions for fetching or providing files.

***

## Interface

### _Fields_

* `fetchForceReload <Boolean>` if set to `true` (default), `fetchServerFile()` will use a "cache buster".

### offerFileToClient (filename, data, type)
* `filename <String>` name of the file to be created. Invalid charactes (not `A-Z` `0-9` `-` `_` `.` and whitespace) will be removed.
* `data <String>` files content
* `type <String>` MIME-Type of the file, default `"text/plain"` for plain text files.

Generates a file and pops up a "download file" dialog in the users browser, so the user can save the `data` to his device.

### requestClientFile (clickEvent)
* `clickEvent <MouseEvent>` required to initiate the "open file" dialog

Pops up the browser's native "open file" dialog, so asks the user to upload a file.

Returns a `<Promise>` with a `<ProgressEvent>`. The file content is the `<ProgressEvent>.target.result`.

### fetchServerFile(url, autoRecognizeDataType)
* `url <String>` URL of file to be fetched
* `autoRecognizeDataType <Boolean>` if `true` (default) the file content will be compiled into an object.

Fetches a file on the sever.

If `fileIo.fetchForceReload=true` a "cache buster" is used to force fetching the file from server instead using the browser cache. "Cache buster" is a query selector (current time) appended to the file URL.

Resturns a `<Promise>`
* on success: an object corresponding to the file type
  * a JSON object for ".json"-files
  * a `DOMParser` instance for ".xml"-files
  * a string for any other files or on `autoRecognizeDataType=false`
* on error:
  * a `ReferenceError` if an error occurred while getting the file (HTTP response code is not `200`)
  * a `SyntaxError` if the file content could not be compiled as required data format
