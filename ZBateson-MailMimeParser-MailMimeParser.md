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

    \ZBateson\MailMimeParser\Message ZBateson\MailMimeParser\MailMimeParser::parse(resource $handle, boolean $isSmtp)

Parses the passed stream handle into a ZBateson\MailMimeParser\Message
object and returns it.

Internally, the message is first copied to a temp stream (with php://temp
which may keep it in memory or write it to disk) and its stream is used.
That way if the message is too large to hold in memory it can be written
to a temporary file if need be.

* Visibility: **public**


#### Arguments
* $handle **resource** - &lt;p&gt;the resource handle to the input stream of the
       mime message&lt;/p&gt;
* $isSmtp **boolean** - &lt;p&gt;if set to true, treats the message as a raw message
from SMTP, ending input on the first &quot;.\r\n&quot; it finds and
replacing &quot;..&quot; at the beginning of a line with a single &quot;.&quot;.&lt;/p&gt;



### filterSmtpLines

    boolean ZBateson\MailMimeParser\MailMimeParser::filterSmtpLines(string $line)

Replaces lines starting with '.

.' with a single dot.  Returns false if a
line containing a single '.' character is found signifying the last line
of the input stream.

* Visibility: **private**


#### Arguments
* $line **string**



### copyToTmpFile

    mixed ZBateson\MailMimeParser\MailMimeParser::copyToTmpFile(resource $tmpHandle, resource $inHandle, boolean $isSmtp)

Copies the input stream $inHandle into the $tmpHandle resource.

Optionally treats the input as an SMTP input message with $isSmtp,
considering end of input to be the first ".\r\n" it encounters.

* Visibility: **protected**


#### Arguments
* $tmpHandle **resource** - &lt;p&gt;the temporary resource handle&lt;/p&gt;
* $inHandle **resource** - &lt;p&gt;the input stream resource handle&lt;/p&gt;
* $isSmtp **boolean** - &lt;p&gt;set to true if $inHandle is an SMTP input stream&lt;/p&gt;


