ZBateson\MailMimeParser\PartStreamRegistry
===============

Factory class for PartStream objects and registration class for Message
handles.

PartStreamRegistry is used for \ZBateson\MailMimeParser\MessageParser to
register Message stream handles for opening with PartStreams, and to open
file handles for specific mime parts of a message.  The PartStreamRegistry
maintains a list of opened resources, closing them either when unregistering
a Message or on destruction.


* Class name: PartStreamRegistry
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $registeredHandles

    private array $registeredHandles





* Visibility: **private**


### $registeredPartStreamHandles

    private array $registeredPartStreamHandles





* Visibility: **private**


Methods
-------


### register

    mixed ZBateson\MailMimeParser\PartStreamRegistry::register(string $id, resource $handle)

Registers an ID for the passed resource handle.



* Visibility: **public**


#### Arguments
* $id **string**
* $handle **resource**



### unregister

    mixed ZBateson\MailMimeParser\PartStreamRegistry::unregister(string $id)

Unregisters the given message ID.



* Visibility: **public**


#### Arguments
* $id **string**



### get

    resource ZBateson\MailMimeParser\PartStreamRegistry::get(string $id)

Returns the resource handle with the passed $id.



* Visibility: **public**


#### Arguments
* $id **string**



### attachPartStreamHandle

    mixed ZBateson\MailMimeParser\PartStreamRegistry::attachPartStreamHandle(\ZBateson\MailMimeParser\MimePart $part, \ZBateson\MailMimeParser\Message $message, integer $start, integer $end)

Creates a part stream handle for the start and end position of the
message stream, and attaches it to the passed MimePart.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart.md)**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message.md)**
* $start **integer**
* $end **integer**


