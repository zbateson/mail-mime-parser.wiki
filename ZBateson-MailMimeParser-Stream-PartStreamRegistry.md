ZBateson\MailMimeParser\Stream\PartStreamRegistry
===============

Factory class for PartStream objects and registration class for Message
handles.

PartStreamRegistry is used for \ZBateson\MailMimeParser\Message\MessageParser to
register Message stream handles for opening with PartStreams, and to open
file handles for specific mime parts of a message.  The PartStreamRegistry
maintains a list of opened resources, closing them either when unregistering
a Message or on destruction.


* Class name: PartStreamRegistry
* Namespace: ZBateson\MailMimeParser\Stream





Properties
----------


### $registeredHandles

    private array $registeredHandles





* Visibility: **private**


### $numRefCountsForHandles

    private array<mixed,integer> $numRefCountsForHandles





* Visibility: **private**


Methods
-------


### register

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::register(string $id, resource $handle)

Registers an ID for the passed resource handle.



* Visibility: **public**


#### Arguments
* $id **string**
* $handle **resource**



### unregister

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::unregister(string $id)

Unregisters the given message ID and closes the associated resource
handle.



* Visibility: **protected**


#### Arguments
* $id **string**



### increaseHandleRefCount

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::increaseHandleRefCount(integer $messageId)

Increases the reference count for streams using the resource handle
associated with the message id.



* Visibility: **public**


#### Arguments
* $messageId **integer**



### decreaseHandleRefCount

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::decreaseHandleRefCount(integer $messageId)

Decreases the reference count for streams using the resource handle
associated with the message id.  Once the reference count hits 0,
unregister is called.



* Visibility: **public**


#### Arguments
* $messageId **integer**



### get

    resource ZBateson\MailMimeParser\Stream\PartStreamRegistry::get(string $id)

Returns the resource handle with the passed $id.



* Visibility: **public**


#### Arguments
* $id **string**



### attachEncodingFilterToStream

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::attachEncodingFilterToStream(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Attaches a stream filter on the passed resource $handle for the part's
encoding.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**



### attachCharsetFilterToStream

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::attachCharsetFilterToStream(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Attaches a mailmimeparser-encode stream filter based on the part's
defined charset.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**



### attachContentPartStreamHandle

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::attachContentPartStreamHandle(\ZBateson\MailMimeParser\Message\MimePart $part, \ZBateson\MailMimeParser\Message $message, integer $start, integer $end)

Creates a part stream handle for the start and end position of the
message stream, and attaches it to the passed MimePart.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $start **integer**
* $end **integer**



### attachOriginalPartStreamHandle

    mixed ZBateson\MailMimeParser\Stream\PartStreamRegistry::attachOriginalPartStreamHandle(\ZBateson\MailMimeParser\Message\MimePart $part, \ZBateson\MailMimeParser\Message $message, integer $start, integer $end)

Creates a part stream handle for the start and end position of the
message stream, and attaches it to the passed MimePart.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $start **integer**
* $end **integer**


