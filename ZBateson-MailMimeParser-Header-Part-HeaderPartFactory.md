ZBateson\MailMimeParser\Header\Part\HeaderPartFactory
===============

Constructs and returns HeaderPart objects.




* Class name: HeaderPartFactory
* Namespace: ZBateson\MailMimeParser\Header\Part







Methods
-------


### newInstance

    \ZBateson\MailMimeParser\Header\Part\HeaderPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newInstance(string $value)

Creates and returns a default HeaderPart for this factory, allowing
subclass factories for specialized HeaderParts.

The default implementation returns a new Token.

* Visibility: **public**


#### Arguments
* $value **string**



### newToken

    \ZBateson\MailMimeParser\Header\Part\Token ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newToken(string $value)

Initializes and returns a new Token.



* Visibility: **public**


#### Arguments
* $value **string**



### newLiteralPart

    \ZBateson\MailMimeParser\Header\Part\LiteralPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newLiteralPart(string $value)

Initializes and returns a new LiteralPart.



* Visibility: **public**


#### Arguments
* $value **string**



### newMimeLiteralPart

    \ZBateson\MailMimeParser\Header\Part\MimeLiteralPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newMimeLiteralPart(string $value)

Initializes and returns a new MimeLiteralPart.



* Visibility: **public**


#### Arguments
* $value **string**



### newCommentPart

    \ZBateson\MailMimeParser\Header\Part\CommentPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newCommentPart(string $value)

Initializes and returns a new CommentPart.



* Visibility: **public**


#### Arguments
* $value **string**



### newAddressPart

    \ZBateson\MailMimeParser\Header\Part\AddressPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newAddressPart(string $name, string $email)

Initializes and returns a new AddressPart.



* Visibility: **public**


#### Arguments
* $name **string**
* $email **string**



### newAddressGroupPart

    \ZBateson\MailMimeParser\Header\Part\AddressGroupPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newAddressGroupPart(array $addresses, string $name)

Initializes and returns a new AddressGroupPart



* Visibility: **public**


#### Arguments
* $addresses **array**
* $name **string**



### newDatePart

    \ZBateson\MailMimeParser\Header\Part\DatePart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newDatePart(string $value)

Initializes and returns a new DatePart



* Visibility: **public**


#### Arguments
* $value **string**



### newParameterPart

    \ZBateson\MailMimeParser\Header\Part\ParameterPart ZBateson\MailMimeParser\Header\Part\HeaderPartFactory::newParameterPart(string $name, string $value)

Initializes and returns a new ParameterPart.



* Visibility: **public**


#### Arguments
* $name **string**
* $value **string**


