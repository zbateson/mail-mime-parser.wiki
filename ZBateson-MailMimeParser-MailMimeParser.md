ZBateson\MailMimeParser\MailMimeParser
===============

Parses a MIME message into a \ZBateson\MailMimeParser\Message object.

To invoke, call parse on a MailMimeParser object.

$handle = fopen('path/to/file.txt');
$parser = new MailMimeParser();
$parser->parse($handle);
fclose($handle);


* Class name: MailMimeParser
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $di

    protected \ZBateson\MailMimeParser\SimpleDi $di





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MailMimeParser::__construct()

Sets up the parser.



* Visibility: **public**




### parse

    \ZBateson\MailMimeParser\Message ZBateson\MailMimeParser\MailMimeParser::parse(resource|string $handleOrString)

Parses the passed stream handle into a ZBateson\MailMimeParser\Message
object and returns it.

Internally, the message is first copied to a temp stream (with php://temp
which may keep it in memory or write it to disk) and its stream is used.
That way if the message is too large to hold in memory it can be written
to a temporary file if need be.

* Visibility: **public**


#### Arguments
* $handleOrString **resource|string** - &lt;p&gt;the resource handle to the input
       stream of the mime message, or a string containing a mime message&lt;/p&gt;


