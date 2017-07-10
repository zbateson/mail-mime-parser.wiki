ZBateson\MailMimeParser\Message\MessageParser
===============

Parses a mail mime message into its component parts.  To invoke, call
MailMimeParser::parse.




* Class name: MessageParser
* Namespace: ZBateson\MailMimeParser\Message





Properties
----------


### $message

    protected \ZBateson\MailMimeParser\Message $message





* Visibility: **protected**


### $partFactory

    protected \ZBateson\MailMimeParser\Message\MimePartFactory $partFactory





* Visibility: **protected**


### $partStreamRegistry

    protected \ZBateson\MailMimeParser\Stream\PartStreamRegistry $partStreamRegistry





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Message\MessageParser::__construct(\ZBateson\MailMimeParser\Message $m, \ZBateson\MailMimeParser\Message\MimePartFactory $pf, \ZBateson\MailMimeParser\Stream\PartStreamRegistry $psr)

Sets up the parser with its dependencies.



* Visibility: **public**


#### Arguments
* $m **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $pf **[ZBateson\MailMimeParser\Message\MimePartFactory](ZBateson-MailMimeParser-Message-MimePartFactory)**
* $psr **[ZBateson\MailMimeParser\Stream\PartStreamRegistry](ZBateson-MailMimeParser-Stream-PartStreamRegistry)**



### parse

    \ZBateson\MailMimeParser\Message ZBateson\MailMimeParser\Message\MessageParser::parse(resource $fhandle)

Parses the passed stream handle into the ZBateson\MailMimeParser\Message
object and returns it.



* Visibility: **public**


#### Arguments
* $fhandle **resource** - &lt;p&gt;the resource handle to the input stream of the
       mime message&lt;/p&gt;



### addRawHeaderToPart

    mixed ZBateson\MailMimeParser\Message\MessageParser::addRawHeaderToPart(string $header, \ZBateson\MailMimeParser\Message\MimePart $part)

Ensures the header isn't empty, and contains a colon character, then
splits it and assigns it to $part



* Visibility: **private**


#### Arguments
* $header **string**
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### readHeaders

    mixed ZBateson\MailMimeParser\Message\MessageParser::readHeaders(resource $handle, \ZBateson\MailMimeParser\Message\MimePart $part)

Reads header lines up to an empty line, adding them to the passed $part.



* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;the resource handle to read from&lt;/p&gt;
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)** - &lt;p&gt;the current part to add
       headers to&lt;/p&gt;



### findPartBoundaries

    mixed ZBateson\MailMimeParser\Message\MessageParser::findPartBoundaries(resource $handle, string $boundary, integer $boundaryLength, boolean $endBoundaryFound)

Finds the end of the Mime part at the current read position in $handle
and sets $boundaryLength to the number of bytes in the part, and
$endBoundaryFound to true if it's an 'end' boundary, meaning there are no
further parts for the current mime part (ends with --).



* Visibility: **private**


#### Arguments
* $handle **resource**
* $boundary **string**
* $boundaryLength **integer**
* $endBoundaryFound **boolean**



### addToParent

    mixed ZBateson\MailMimeParser\Message\MessageParser::addToParent(\ZBateson\MailMimeParser\Message\MimePart $part)

Adds the part to its parent.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### attachStreamHandles

    mixed ZBateson\MailMimeParser\Message\MessageParser::attachStreamHandles(\ZBateson\MailMimeParser\Message\type $handle, \ZBateson\MailMimeParser\Message\MimePart $part, \ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\Message\type $contentStartPos, \ZBateson\MailMimeParser\Message\type $boundaryLength)





* Visibility: **protected**


#### Arguments
* $handle **ZBateson\MailMimeParser\Message\type**
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $contentStartPos **ZBateson\MailMimeParser\Message\type**
* $boundaryLength **ZBateson\MailMimeParser\Message\type**



### readPartContent

    boolean ZBateson\MailMimeParser\Message\MessageParser::readPartContent(resource $handle, \ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\Message\MimePart $part, string $boundary, boolean $skipPart)

Reads the content of a mime part up to a boundary, or the entire message
if no boundary is specified.

readPartContent may be called to skip to the first boundary to read its
headers, in which case $skipPart should be true.

If the end boundary is found, the method returns true.

* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;the input stream resource&lt;/p&gt;
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)** - &lt;p&gt;the current Message
       object&lt;/p&gt;
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)** - &lt;p&gt;the current MimePart
       object to load the content into.&lt;/p&gt;
* $boundary **string** - &lt;p&gt;the MIME boundary&lt;/p&gt;
* $skipPart **boolean** - &lt;p&gt;pass true if the intention is to read up to the
beginning MIME boundary&#039;s headers&lt;/p&gt;



### getParentBoundary

    string ZBateson\MailMimeParser\Message\MessageParser::getParentBoundary(string $curBoundary, \ZBateson\MailMimeParser\Message\MimePart $parent)

Returns the boundary from the parent MimePart, or the current boundary if
$parent is null



* Visibility: **private**


#### Arguments
* $curBoundary **string**
* $parent **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### newMimePartForMessage

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MessageParser::newMimePartForMessage(\ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\Message\MimePart $parent)

Instantiates and returns a new MimePart setting the part's parent to
either the passed $parent, or $message if $parent is null.



* Visibility: **private**


#### Arguments
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $parent **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### readMimeMessageBoundaryParts

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MessageParser::readMimeMessageBoundaryParts(resource $handle, \ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\Message\MimePart $parent, \ZBateson\MailMimeParser\Message\MimePart $part, string $boundary, boolean $skipFirst)

Keeps reading if an end boundary is found, to find the parent's boundary
and the part's content.



* Visibility: **private**


#### Arguments
* $handle **resource**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $parent **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $boundary **string**
* $skipFirst **boolean**



### readMimeMessagePart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MessageParser::readMimeMessagePart(resource $handle, \ZBateson\MailMimeParser\Message $message, \ZBateson\MailMimeParser\Message\MimePart $part)

Finds the boundaries for the current MimePart, reads its content and
creates and returns the next part, setting its parent part accordingly.



* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;The handle to read from&lt;/p&gt;
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)** - &lt;p&gt;The current Message&lt;/p&gt;
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### findNextUUEncodedPartPosition

    mixed ZBateson\MailMimeParser\Message\MessageParser::findNextUUEncodedPartPosition(resource $handle)

Extracts the filename and end position of a UUEncoded part.

The filename is set to the passed $nextFilename parameter.  The end
position is returned.

* Visibility: **private**


#### Arguments
* $handle **resource** - &lt;p&gt;the current file handle&lt;/p&gt;



### readUUEncodedOrPlainTextPart

    string ZBateson\MailMimeParser\Message\MessageParser::readUUEncodedOrPlainTextPart(resource $handle, \ZBateson\MailMimeParser\Message $message)

Reads one part of a UUEncoded message and adds it to the passed Message
as a MimePart.

The method reads up to the first 'begin' part of the message, or to the
end of the message if no 'begin' exists.

* Visibility: **protected**


#### Arguments
* $handle **resource**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**



### read

    mixed ZBateson\MailMimeParser\Message\MessageParser::read(resource $handle, \ZBateson\MailMimeParser\Message $message)

Reads the message from the input stream $handle into $message.

The method will loop to read headers and find and parse multipart-mime
message parts and uuencoded attachments (as mime-parts), adding them to
the passed Message object.

* Visibility: **protected**


#### Arguments
* $handle **resource**
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**


