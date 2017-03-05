ZBateson\MailMimeParser\Header\Consumer\ConsumerService
===============

Simple service provider for consumer singletons.




* Class name: ConsumerService
* Namespace: ZBateson\MailMimeParser\Header\Consumer





Properties
----------


### $partFactory

    protected \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory





* Visibility: **protected**


### $mimeLiteralPartFactory

    protected \ZBateson\MailMimeParser\Header\Part\MimeLiteralPartFactory $mimeLiteralPartFactory





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Header\Consumer\ConsumerService::__construct(\ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory, \ZBateson\MailMimeParser\Header\Part\MimeLiteralPartFactory $mimeLiteralPartFactory)

Sets up the HeaderPartFactory member variable.



* Visibility: **public**


#### Arguments
* $partFactory **[ZBateson\MailMimeParser\Header\Part\HeaderPartFactory](ZBateson-MailMimeParser-Header-Part-HeaderPartFactory)**
* $mimeLiteralPartFactory **[ZBateson\MailMimeParser\Header\Part\MimeLiteralPartFactory](ZBateson-MailMimeParser-Header-Part-MimeLiteralPartFactory)**



### getAddressBaseConsumer

    \ZBateson\MailMimeParser\Header\Consumer\AddressBaseConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getAddressBaseConsumer()

Returns the AddressBaseConsumer singleton instance.



* Visibility: **public**




### getAddressConsumer

    \ZBateson\MailMimeParser\Header\Consumer\AddressConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getAddressConsumer()

Returns the AddressConsumer singleton instance.



* Visibility: **public**




### getAddressGroupConsumer

    \ZBateson\MailMimeParser\Header\Consumer\AddressGroupConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getAddressGroupConsumer()

Returns the AddressGroupConsumer singleton instance.



* Visibility: **public**




### getCommentConsumer

    \ZBateson\MailMimeParser\Header\Consumer\CommentConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getCommentConsumer()

Returns the CommentConsumer singleton instance.



* Visibility: **public**




### getGenericConsumer

    \ZBateson\MailMimeParser\Header\Consumer\GenericConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getGenericConsumer()

Returns the GenericConsumer singleton instance.



* Visibility: **public**




### getSubjectConsumer

    \ZBateson\MailMimeParser\Header\Consumer\SubjectConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getSubjectConsumer()

Returns the SubjectConsumer singleton instance.



* Visibility: **public**




### getQuotedStringConsumer

    \ZBateson\MailMimeParser\Header\Consumer\QuotedStringConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getQuotedStringConsumer()

Returns the QuotedStringConsumer singleton instance.



* Visibility: **public**




### getDateConsumer

    \ZBateson\MailMimeParser\Header\Consumer\DateConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getDateConsumer()

Returns the DateConsumer singleton instance.



* Visibility: **public**




### getParameterConsumer

    \ZBateson\MailMimeParser\Header\Consumer\ParameterConsumer ZBateson\MailMimeParser\Header\Consumer\ConsumerService::getParameterConsumer()

Returns the ParameterConsumer singleton instance.



* Visibility: **public**



