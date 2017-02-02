ZBateson\MailMimeParser\SimpleDi
===============

Dependency injection container for use by ZBateson\MailMimeParser - because a
more complex one seems like overkill.

Constructs objects and whatever dependencies they require.


* Class name: SimpleDi
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $partFactory

    protected \ZBateson\MailMimeParser\Message\MimePartFactory $partFactory





* Visibility: **protected**


### $partStreamRegistry

    protected \ZBateson\MailMimeParser\Stream\PartStreamRegistry $partStreamRegistry





* Visibility: **protected**


### $headerFactory

    protected \ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory





* Visibility: **protected**


### $headerPartFactory

    protected \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $headerPartFactory





* Visibility: **protected**


### $mimeLiteralPartFactory

    protected \ZBateson\MailMimeParser\Header\Part\MimeLiteralPartFactory $mimeLiteralPartFactory





* Visibility: **protected**


### $consumerService

    protected \ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService





* Visibility: **protected**


### $messageWriterService

    protected \ZBateson\MailMimeParser\Message\Writer\MessageWriterService $messageWriterService





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\SimpleDi::__construct()

Constructs a SimpleDi - call singleton() to invoke



* Visibility: **private**




### singleton

    \ZBateson\MailMimeParser\SimpleDi ZBateson\MailMimeParser\SimpleDi::singleton()

Returns the singleton instance.



* Visibility: **public**
* This method is **static**.




### getInstance

    mixed ZBateson\MailMimeParser\SimpleDi::getInstance(string $var, string $class)

Returns a singleton 'service' instance for the given service named $var
with a class type of $class.



* Visibility: **protected**


#### Arguments
* $var **string** - &lt;p&gt;the name of the service&lt;/p&gt;
* $class **string** - &lt;p&gt;the name of the class&lt;/p&gt;



### newMessageParser

    \ZBateson\MailMimeParser\Message\MessageParser ZBateson\MailMimeParser\SimpleDi::newMessageParser()

Constructs and returns a new MessageParser object.



* Visibility: **public**




### newMessage

    \ZBateson\MailMimeParser\Message ZBateson\MailMimeParser\SimpleDi::newMessage()

Constructs and returns a new Message object.



* Visibility: **public**




### getMessageWriterService

    \ZBateson\MailMimeParser\Message\Writer\MessageWriterService ZBateson\MailMimeParser\SimpleDi::getMessageWriterService()

Returns a MessageWriterService instance.



* Visibility: **public**




### newCharsetConverter

    \ZBateson\MailMimeParser\Stream\Helper\CharsetConverter ZBateson\MailMimeParser\SimpleDi::newCharsetConverter(string $fromCharset, string $toCharset)

Constructs and returns a new CharsetConverter object.



* Visibility: **public**


#### Arguments
* $fromCharset **string** - &lt;p&gt;source charset&lt;/p&gt;
* $toCharset **string** - &lt;p&gt;destination charset&lt;/p&gt;



### getPartFactory

    \ZBateson\MailMimeParser\Message\MimePartFactory ZBateson\MailMimeParser\SimpleDi::getPartFactory()

Returns the part factory service instance.



* Visibility: **public**




### getHeaderFactory

    \ZBateson\MailMimeParser\Header\HeaderFactory ZBateson\MailMimeParser\SimpleDi::getHeaderFactory()

Returns the header factory service instance.



* Visibility: **public**




### getPartStreamRegistry

    \ZBateson\MailMimeParser\Stream\PartStreamRegistry ZBateson\MailMimeParser\SimpleDi::getPartStreamRegistry()

Returns the part stream registry service instance.  The method also
registers the stream extension by calling registerStreamExtensions.



* Visibility: **public**




### getHeaderPartFactory

    \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory ZBateson\MailMimeParser\SimpleDi::getHeaderPartFactory()

Returns the part factory service



* Visibility: **public**




### getMimeLiteralPartFactory

    \ZBateson\MailMimeParser\Header\Part\MimeLiteralPartFactory ZBateson\MailMimeParser\SimpleDi::getMimeLiteralPartFactory()

Returns the MimeLiteralPartFactory service



* Visibility: **public**




### getConsumerService

    \ZBateson\MailMimeParser\Header\Consumer\ConsumerService ZBateson\MailMimeParser\SimpleDi::getConsumerService()

Returns the header consumer service



* Visibility: **public**




### registerStreamExtensions

    mixed ZBateson\MailMimeParser\SimpleDi::registerStreamExtensions()

Registers stream extensions for PartStream and CharsetStreamFilter



* Visibility: **protected**



