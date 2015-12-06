ZBateson\MailMimeParser\MessageParser
===============

Parses a mail mime message into its component parts.  To invoke, call
MailMimeParser::parse.




* Class name: MessageParser
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $message

    protected \ZBateson\MailMimeParser\Message $message





* Visibility: **protected**


### $partFactory

    protected \ZBateson\MailMimeParser\MimePartFactory $partFactory





* Visibility: **protected**


### $partStreamRegistry

    protected \ZBateson\MailMimeParser\PartStreamRegistry $partStreamRegistry





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MessageParser::__construct(\ZBateson\MailMimeParser\Message $m, \ZBateson\MailMimeParser\MimePartFactory $pf, \ZBateson\MailMimeParser\PartStreamRegistry $psr)

Sets up the parser with its dependencies.



* Visibility: **public**


#### Arguments
* $m **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message.md)**
* $pf **[ZBateson\MailMimeParser\MimePartFactory](ZBateson-MailMimeParser-MimePartFactory.md)**
* $psr **[ZBateson\MailMimeParser\PartStreamRegistry](ZBateson-MailMimeParser-PartStreamRegistry.md)**



### parse

    \ZBateson\MailMimeParser\Message ZBateson\MailMimeParser\MessageParser::parse(resource $fhandle)

Parses the passed stream handle into the ZBateson\MailMimeParser\Message
object and returns it.



* Visibility: **public**


#### Arguments
* $fhandle **resource** - &lt;p&gt;the resource handle to the input stream of the
       mime message&lt;/p&gt;



### readHeaders

    mixed ZBateson\MailMimeParser\MessageParser::readHeaders(resource $handle, \ZBateson\MailMimeParser\MimePart $part)

Reads header lines up to an empty line, adding them to the passed $part.



* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;the resource handle to read from&lt;/p&gt;
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart.md)** - &lt;p&gt;the current part to add
       headers to&lt;/p&gt;



### readPartContent

    boolean ZBateson\MailMimeParser\MessageParser::readPartContent(resource $handle, \ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\MimePart $part, string $boundary, boolean $skipPart)

Reads the content of a mime part up to a boundary, or the entire message
if no boundary is specified.

readPartContent may be called to skip to the first boundary to read its
headers, in which case $skipPart should be true.

If the end boundary is found, the method returns true.

* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;the input stream resource&lt;/p&gt;
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message.md)** - &lt;p&gt;the current Message
       object&lt;/p&gt;
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart.md)** - &lt;p&gt;the current MimePart
       object to load the content into.&lt;/p&gt;
* $boundary **string** - &lt;p&gt;the MIME boundary&lt;/p&gt;
* $skipPart **boolean** - &lt;p&gt;pass true if the intention is to read up to the
beginning MIME boundary&#039;s headers&lt;/p&gt;



### read

    mixed ZBateson\MailMimeParser\MessageParser::read(\ZBateson\MailMimeParser\type $handle, \ZBateson\MailMimeParser\Message $message)

Reads the message from the input stream $handle into $message.

The method will loop to read headers and find and parse multipart-mime
message parts, adding them to the $message.

* Visibility: **protected**


#### Arguments
* $handle **ZBateson\MailMimeParser\type**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message.md)**


