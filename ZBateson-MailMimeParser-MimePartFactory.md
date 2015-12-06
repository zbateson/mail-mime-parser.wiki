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
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory.md)**



### newMimePart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePartFactory::newMimePart()

Constructs a new MimePart object and returns it



* Visibility: **public**



