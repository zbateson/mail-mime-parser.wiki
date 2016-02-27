ZBateson\MailMimeParser\MimePartFactory
===============

Description of MimePartFactory




* Class name: MimePartFactory
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $headerFactory

    protected \ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MimePartFactory::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory)

Creates a MimePartFactory instance with its dependencies.



* Visibility: **public**


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**



### newMimePart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePartFactory::newMimePart()

Constructs a new MimePart object and returns it



* Visibility: **public**




### newNonMimePart

    \ZBateson\MailMimeParser\NonMimePart ZBateson\MailMimeParser\MimePartFactory::newNonMimePart()

Constructs a new NonMimePart object and returns it



* Visibility: **public**




### newUUEncodedPart

    mixed ZBateson\MailMimeParser\MimePartFactory::newUUEncodedPart(integer $mode, string $filename)

Constructs a new UUEncodedPart object and returns it



* Visibility: **public**


#### Arguments
* $mode **integer**
* $filename **string**


