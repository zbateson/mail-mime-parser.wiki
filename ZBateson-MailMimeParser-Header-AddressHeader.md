ZBateson\MailMimeParser\Header\AddressHeader
===============

Reads an address list header using the AddressBaseConsumer.

An address list may consist of one or more addresses and address groups.
Each address separated by a comma, and each group separated by a semi-colon.

For full specifications, see https://www.ietf.org/rfc/rfc2822.txt


* Class name: AddressHeader
* Namespace: ZBateson\MailMimeParser\Header
* Parent class: [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)





Properties
----------


### $addresses

    protected array<mixed,\ZBateson\MailMimeParser\Header\Part\AddressPart> $addresses = array()





* Visibility: **protected**


### $groups

    protected array<mixed,\ZBateson\MailMimeParser\Header\Part\AddressGroupPart> $groups = array()





* Visibility: **protected**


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


### getConsumer

    \ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer ZBateson\MailMimeParser\Header\AbstractHeader::getConsumer(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService)

Returns the header's Consumer



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService)**



### setParseHeaderValue

    mixed ZBateson\MailMimeParser\Header\AbstractHeader::setParseHeaderValue(\ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer $consumer)

Calls the consumer and assigns the parsed parts to member variables.

The default implementation assigns the returned value to $this->part.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)


#### Arguments
* $consumer **[ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)**



### getAddresses

    array<mixed,\ZBateson\MailMimeParser\Header\ZBateson\MailMimeParser\Header\Part\AddressPart> ZBateson\MailMimeParser\Header\AddressHeader::getAddresses()

Returns all address parts in the header including all addresses that are
in groups.



* Visibility: **public**




### getGroups

    array<mixed,\ZBateson\MailMimeParser\Header\ZBateson\MailMimeParser\Header\Part\AddressGroupPart> ZBateson\MailMimeParser\Header\AddressHeader::getGroups()

Returns all group parts in the header.



* Visibility: **public**




### hasAddress

    boolean ZBateson\MailMimeParser\Header\AddressHeader::hasAddress(string $email)

Returns true if an address exists with the passed email address.

Comparison is done case insensitively.

* Visibility: **public**


#### Arguments
* $email **string**



### getPersonName

    string ZBateson\MailMimeParser\Header\AddressHeader::getPersonName()

Returns the name associated with the first email address (or group) to
complement getValue()



* Visibility: **public**




### __construct

    mixed ZBateson\MailMimeParser\Header\AbstractHeader::__construct(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, string $name, string $value)

Assigns the header's name and raw value, then calls getConsumer and
parseHeaderValue to extract a parsed value.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService)**
* $name **string**
* $value **string**



### getParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\AbstractHeader::getParts()

Returns an array of HeaderPart objects associated with this header.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)




### getValue

    string ZBateson\MailMimeParser\Header\AbstractHeader::getValue()

Returns the parsed value of the header -- calls getValue on $this->part



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)




### getRawValue

    string ZBateson\MailMimeParser\Header\AbstractHeader::getRawValue()

Returns the raw value of the header prior to any processing.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)




### getName

    string ZBateson\MailMimeParser\Header\AbstractHeader::getName()

Returns the name of the header.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)




### __toString

    string ZBateson\MailMimeParser\Header\AbstractHeader::__toString()

Returns the string representation of the header.  At the moment this is
just in the form of:

<HeaderName>: <RawValue>

No additional processing is performed (for instance to wrap long lines.)

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader)



