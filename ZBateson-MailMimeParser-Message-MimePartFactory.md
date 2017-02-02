ZBateson\MailMimeParser\Message\MimePartFactory
===============

Description of MimePartFactory




* Class name: MimePartFactory
* Namespace: ZBateson\MailMimeParser\Message





Properties
----------


### $headerFactory

    protected \ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory





* Visibility: **protected**


### $messageWriterService

    protected \ZBateson\MailMimeParser\Message\Writer\MessageWriterService $messageWriterService





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Message\MimePartFactory::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory, \ZBateson\MailMimeParser\Message\Writer\MessageWriterService $messageWriterService)

Creates a MimePartFactory instance with its dependencies.



* Visibility: **public**


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**
* $messageWriterService **[ZBateson\MailMimeParser\Message\Writer\MessageWriterService](ZBateson-MailMimeParser-Message-Writer-MessageWriterService)**



### newMimePart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MimePartFactory::newMimePart()

Constructs a new MimePart object and returns it



* Visibility: **public**




### newNonMimePart

    \ZBateson\MailMimeParser\Message\NonMimePart ZBateson\MailMimeParser\Message\MimePartFactory::newNonMimePart()

Constructs a new NonMimePart object and returns it



* Visibility: **public**




### newUUEncodedPart

    mixed ZBateson\MailMimeParser\Message\MimePartFactory::newUUEncodedPart(integer $mode, string $filename)

Constructs a new UUEncodedPart object and returns it



* Visibility: **public**


#### Arguments
* $mode **integer**
* $filename **string**


