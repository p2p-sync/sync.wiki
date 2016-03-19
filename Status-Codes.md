To allow nodes to equip requests as well as responses with information about the success of its sent message,
a flag can be set with predefined status codes. The current list of these codes can be found [here](https://github.com/p2p-sync/sync/blob/master/src/main/java/org/rmatil/sync/core/messaging/StatusCode.java).

* `StatusCode.NONE`: Used for initial requests which do not have any status yet
* `StatusCode.ACCEPTED`: If the request was accepted and the corresponding operation executed
* `StatusCode.DENIED`: If the client sending the response has denied the request. A rescheduling of the exchange might be necessary to complete the operation
* `StatusCode.CONFLICT`: If the client has a conflict if he would execute the requested action
* `StatusCode.ERROR`: If an exception occurs on the receiving node which does not allow to complete the sent operation
* `StatusCode.REQUEST_OBSOLETE`: If the client already has the same state as offered in an `FileOfferRequest`
* `StatusCode.ACCESS_DENIED`: If the sending client is not authorized to start a particular action on the receiving client
* `StatusCode.FILE_CHANGED`:  The status code of a file exchange message, if the file has changed while transmitting
* `StatusCode.FILE_MISSING`: The status code of a file exchange, if the requested file has been lost