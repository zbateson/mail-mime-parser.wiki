ZBateson\MailMimeParser\Header\AbstractHeader
===============

Abstract base class representing a mime email&#039;s header.

The base class sets up the header's consumer, sets the name of the header and
calls the consumer to parse the header's value.

AbstractHeader::getConsumer is an abstract method that must be overridden to
return an appropriate Consumer\AbstractConsumer type.

AbstractHeader::parseHeaderValue shou


* Class name: AbstractHeader
* Namespace: ZBateson\MailMimeParser\Header
* This is an **abstract** class





Properties
----------


### $name

    protected string $name





* Visibility: **protected**


### $parts

    protected array<mixed,\ZBateson\MailMimeParser\Header\Consumer\Part\HeaderPart> $parts





* Visibility: **protected**


### $rawValue

    protected string $rawValue





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Header\AbstractHeader::__construct(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, string $name, string $value)

Assigns the header's name and raw value, then calls getConsumer and
parseHeaderValue to extract a parsed value.



* Visibility: **public**


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService.md)**
* $name **string**
* $value **string**



### getConsumer

    \ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer ZBateson\MailMimeParser\Header\AbstractHeader::getConsumer(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService)

Returns the header's Consumer



* Visibility: **protected**
* This method is **abstract**.


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService.md)**



### setParseHeaderValue

    mixed ZBateson\MailMimeParser\Header\AbstractHeader::setParseHeaderValue(\ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer $consumer)

Calls the consumer and assigns the parsed parts to member variables.

The default implementation assigns the returned value to $this->part.

* Visibility: **protected**


#### Arguments
* $consumer **[ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)**



### getParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\AbstractHeader::getParts()

Returns an array of HeaderPart objects associated with this header.



* Visibility: **public**




### getValue

    string ZBateson\MailMimeParser\Header\AbstractHeader::getValue()

Returns the parsed value of the header -- calls getValue on $this->part



* Visibility: **public**




### getRawValue

    string ZBateson\MailMimeParser\Header\AbstractHeader::getRawValue()

Returns the raw value of the header prior to any processing.



* Visibility: **public**




### getName

    string ZBateson\MailMimeParser\Header\AbstractHeader::getName()

Returns the name of the header.



* Visibility: **public**




### __toString

    string ZBateson\MailMimeParser\Header\AbstractHeader::__toString()

Returns the string representation of the header.  At the moment this is
just in the form of:

<HeaderName>: <RawValue>

No additional processing is performed (for instance to wrap long lines.)

* Visibility: **public**



