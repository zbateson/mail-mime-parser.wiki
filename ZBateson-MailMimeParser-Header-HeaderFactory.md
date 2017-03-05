ZBateson\MailMimeParser\Header\HeaderFactory
===============

Constructs various AbstractHeader types depending on the type of header
passed.

If the passed header resolves to a specific defined header type, it is parsed
as such.  Otherwise, a GenericHeader is instantiated and returned.  Headers
are mapped as follows:

AddressHeader: From, To, Cc, Bcc, Sender, Reply-To, Resent-From, Resent-To,
Resent-Cc, Resent-Bcc, Resent-Reply-To
DateHeader: Date, Resent-Date, Delivery-Date, Expires, Expiry-Date, Reply-By
ParameterHeader: Content-Type, Content-Disposition


* Class name: HeaderFactory
* Namespace: ZBateson\MailMimeParser\Header





Properties
----------


### $consumerService

    protected \ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService





* Visibility: **protected**


### $types

    protected array<mixed,string[]> $types = array('ZBateson\MailMimeParser\Header\AddressHeader' => array('from', 'to', 'cc', 'bcc', 'sender', 'reply-to', 'resent-from', 'resent-to', 'resent-cc', 'resent-bcc', 'resent-reply-to'), 'ZBateson\MailMimeParser\Header\DateHeader' => array('date', 'resent-date', 'delivery-date', 'expires', 'expiry-date', 'reply-by'), 'ZBateson\MailMimeParser\Header\ParameterHeader' => array('content-type', 'content-disposition'), 'ZBateson\MailMimeParser\Header\SubjectHeader' => array('subject'))





* Visibility: **protected**


### $genericType

    protected string $genericType = 'ZBateson\MailMimeParser\Header\GenericHeader'





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Header\HeaderFactory::__construct(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService)

Instantiates member variables with the passed objects.



* Visibility: **public**


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService)**



### getClassFor

    string ZBateson\MailMimeParser\Header\HeaderFactory::getClassFor(string $name)

Returns the name of an AbstractHeader class for the passed header name.



* Visibility: **private**


#### Arguments
* $name **string**



### newInstance

    \ZBateson\MailMimeParser\Header\AbstractHeader ZBateson\MailMimeParser\Header\HeaderFactory::newInstance(string $name, string $value)

Creates an AbstractHeader instance for the passed header name and value,
and returns it.



* Visibility: **public**


#### Arguments
* $name **string**
* $value **string**


