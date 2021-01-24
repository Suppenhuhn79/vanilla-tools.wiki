# fileIo namespace

Functions for fetching or providing files.

***

### offerFileToClient(filename, data)
* `filename` \<String> name of the file to be created. Invalid charactes (not `A-Z` `0-9` `-` `_` `.` and whitespace) will be removed.
* `data` \<String> files content

Generates a file (plain text) and pops up a "download file" dialog in the users browser, so the user can save the `data` to his device.

### requestClientFile(clickEvent, callback)
* `clickEvent` \<MouseEvent>
* `callback` \<Function>()

### fetchServerFile(url, callback, autoRecognizeDataType)
* `url` \<String> URL of file to be fetched
* `callback` \<Function> is called after the file has been fetched
* `autoRecognizeDataType` \<Boolean> if `true` (default) the file content will be compiled into a specific object for the callback-result:
  * a JSON object (for ".json"-files),
  * a `DOMParser` instance (for ".xml"-files),
  * a string (for any files or on `autoRecognizeDataType=false`)

Fetches a file on the sever and provides its content to the callback function.

No return value. Calls `callback` with these arguments:
* `url` \<String> URL of fetched file (fetchServerFile() uses async methods, so when fetching multiple files, they do not necessarily callback in original order)
* `result` \<Object> on success, this is the file data as a corresponding object, or the response text of the HTTP get, if an error occured
* `error` \<Error> if an error occurred while getting the file (HTTP response code is not `200`), a `ReferenceError` is given. If the file content could not be compiled as required data format, a `SyntaxError` is given. On success, this is `null`.
