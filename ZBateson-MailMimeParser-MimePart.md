ZBateson\MailMimeParser\MimePart
===============

Represents a single part of a multi-part mime message.

A MimePart object may have any number of child parts, or may be a child
itself with its own parent or parents.

The content of the part can be read from its PartStream resource handle,
accessible via MimePart::getContentResourceHanlde.


* Class name: MimePart
* Namespace: ZBateson\MailMimeParser





Properties
----------


### $headerFactory

    protected \ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory





* Visibility: **protected**


### $headers

    protected array<mixed,\ZBateson\MailMimeParser\Header\AbstractHeader> $headers





* Visibility: **protected**


### $parent

    protected \ZBateson\MailMimeParser\MimePart $parent





* Visibility: **protected**


### $handle

    protected resource $handle





* Visibility: **protected**


### $parts

    protected array<mixed,\ZBateson\MailMimeParser\MimePart> $parts = array()





* Visibility: **protected**


### $mimeToPart

    protected array<mixed,\ZBateson\MailMimeParser\MimePart> $mimeToPart = array()





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MimePart::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory)

Sets up class dependencies.



* Visibility: **public**


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**



### __destruct

    mixed ZBateson\MailMimeParser\MimePart::__destruct()

Closes the attached resource handle.



* Visibility: **public**




### addPart

    mixed ZBateson\MailMimeParser\MimePart::addPart(\ZBateson\MailMimeParser\MimePart $part)

Adds the passed part to the parts array, and registers non-attachment/
non-multipart parts by their content type.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### removePart

    mixed ZBateson\MailMimeParser\MimePart::removePart(\ZBateson\MailMimeParser\MimePart $part)

Unregisters the child part from this part.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getPart(integer $index)

Returns the non-text, non-HTML part at the given 0-based index, or null
if none is set.



* Visibility: **public**


#### Arguments
* $index **integer**



### getAllParts

    array<mixed,\ZBateson\MailMimeParser\MimePart> ZBateson\MailMimeParser\MimePart::getAllParts()

Returns all attachment parts.



* Visibility: **public**




### getPartCount

    integer ZBateson\MailMimeParser\MimePart::getPartCount()

Returns the number of attachments available.



* Visibility: **public**




### getPartByMimeType

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getPartByMimeType(string $mimeType)

Returns the part associated with the passed mime type if it exists.



* Visibility: **public**


#### Arguments
* $mimeType **string**



### hasContent

    boolean ZBateson\MailMimeParser\MimePart::hasContent()

Returns true if there's a content stream associated with the part.



* Visibility: **public**




### isMultiPart

    boolean ZBateson\MailMimeParser\MimePart::isMultiPart()

Returns true if this part's mime type is multipart/*



* Visibility: **public**




### isTextPart

    boolean ZBateson\MailMimeParser\MimePart::isTextPart()

Returns true if this part's mime type is text/plain, text/html or has a
text/* and has a defined 'charset' attribute.



* Visibility: **public**




### attachContentResourceHandle

    mixed ZBateson\MailMimeParser\MimePart::attachContentResourceHandle(resource $contentHandle)

Attaches the resource handle for the part's content.  The attached handle
is closed when the MimePart object is destroyed.



* Visibility: **public**


#### Arguments
* $contentHandle **resource**



### detachContentResourceHandle

    mixed ZBateson\MailMimeParser\MimePart::detachContentResourceHandle()





* Visibility: **protected**




### setContent

    mixed ZBateson\MailMimeParser\MimePart::setContent(string $string)

Sets the content of the part to the passed string (effectively creates
a php://temp stream with the passed content and calls
attachContentResourceHandle with the opened stream).



* Visibility: **public**


#### Arguments
* $string **string**



### getContentResourceHandle

    resource ZBateson\MailMimeParser\MimePart::getContentResourceHandle()

Returns the resource stream handle for the part's content.

The resource is automatically closed by MimePart's destructor and should
not be closed otherwise.

* Visibility: **public**




### getContent

    string ZBateson\MailMimeParser\MimePart::getContent()

Shortcut to reading stream content and assigning it to a string.  Returns
null if the part doesn't have a content stream.



* Visibility: **public**




### setRawHeader

    mixed ZBateson\MailMimeParser\MimePart::setRawHeader(string $name, string $value)

Adds a header with the given $name and $value.

Creates a new \ZBateson\MailMimeParser\Header\AbstractHeader object and
registers it as a header.

* Visibility: **public**


#### Arguments
* $name **string**
* $value **string**



### removeHeader

    mixed ZBateson\MailMimeParser\MimePart::removeHeader(string $name)

Removes the header with the given name



* Visibility: **public**


#### Arguments
* $name **string**



### getHeader

    \ZBateson\MailMimeParser\Header\AbstractHeader ZBateson\MailMimeParser\MimePart::getHeader(string $name)

Returns the AbstractHeader object for the header with the given $name

Note that mime headers aren't case sensitive.

* Visibility: **public**


#### Arguments
* $name **string**



### getHeaderValue

    string ZBateson\MailMimeParser\MimePart::getHeaderValue(string $name, string $defaultValue)

Returns the string value for the header with the given $name.

Note that mime headers aren't case sensitive.

* Visibility: **public**


#### Arguments
* $name **string**
* $defaultValue **string**



### getHeaders

    array<mixed,\ZBateson\MailMimeParser\Header\AbstractHeader> ZBateson\MailMimeParser\MimePart::getHeaders()

Returns the full array of headers for this part.



* Visibility: **public**




### getHeaderParameter

    string ZBateson\MailMimeParser\MimePart::getHeaderParameter(string $header, string $param, string $defaultValue)

Returns a parameter of the header $header, given the parameter named
$param.

Only headers of type
\ZBateson\MailMimeParser\Header\ParameterHeader have parameters.
Content-Type and Content-Disposition are examples of headers with
parameters. "Charset" is a common parameter of Content-Type.

* Visibility: **public**


#### Arguments
* $header **string**
* $param **string**
* $defaultValue **string**



### setParent

    mixed ZBateson\MailMimeParser\MimePart::setParent(\ZBateson\MailMimeParser\MimePart $part)

Sets the parent part.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getParent

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getParent()

Returns this part's parent.



* Visibility: **public**




### setCharsetStreamFilterOnStream

    resource ZBateson\MailMimeParser\MimePart::setCharsetStreamFilterOnStream(resource $handle)

Sets up a mailmimeparser-encode stream filter on the passed stream
resource handle if applicable and returns a reference to the filter.



* Visibility: **private**


#### Arguments
* $handle **resource**



### setTransferEncodingFilterOnStream

    resource ZBateson\MailMimeParser\MimePart::setTransferEncodingFilterOnStream(resource $fromHandle, resource $toHandle, \ZBateson\MailMimeParser\Stream\StreamLeftover $leftovers)

Appends a stream filter the passed resource handle based on the type of
encoding for the current mime part.

Unfortunately PHP seems to error out allocating memory for
stream_filter_make_writable in Base64EncodeStreamFilter using
STREAM_FILTER_WRITE, and HHVM doesn't seem to remove the filter properly
for STREAM_FILTER_READ, so the function appends a read filter on
$fromHandle if running through 'php', and a write filter on $toHandle if
using HHVM.

* Visibility: **private**


#### Arguments
* $fromHandle **resource**
* $toHandle **resource**
* $leftovers **[ZBateson\MailMimeParser\Stream\StreamLeftover](ZBateson-MailMimeParser-Stream-StreamLeftover)**



### isUUEncoded

    boolean ZBateson\MailMimeParser\MimePart::isUUEncoded()

Returns true if the content-transfer-encoding header of the current part
is set to 'x-uuencode'.



* Visibility: **private**




### filterTextBeforeCopying

    mixed ZBateson\MailMimeParser\MimePart::filterTextBeforeCopying(string $read, boolean $first, string $lastChars)

Filters out single line feed (CR or LF) characters from text input and
replaces them with CRLF, assigning the result to $read.  Also trims out
any starting and ending CRLF characters in the stream.



* Visibility: **private**


#### Arguments
* $read **string** - &lt;p&gt;the read string, and where the result will be written
       to&lt;/p&gt;
* $first **boolean** - &lt;p&gt;set to true if this is the first set of read
characters from the stream (ltrims CRLF)&lt;/p&gt;
* $lastChars **string** - &lt;p&gt;contains any CRLF characters from the last $read
line if it ended with a CRLF (because they&#039;re trimmed from the
end, and get prepended to $read).&lt;/p&gt;



### copyContentStream

    mixed ZBateson\MailMimeParser\MimePart::copyContentStream(resource $fromHandle, resource $toHandle)

Copies the content of the $fromHandle stream into the $toHandle stream,
maintaining the current read position in $fromHandle and writing
uuencode headers.



* Visibility: **private**


#### Arguments
* $fromHandle **resource**
* $toHandle **resource**



### writeHeadersTo

    mixed ZBateson\MailMimeParser\MimePart::writeHeadersTo(resource $handle)

Writes out headers and follows them with an empty line.



* Visibility: **protected**


#### Arguments
* $handle **resource**



### writeContentTo

    mixed ZBateson\MailMimeParser\MimePart::writeContentTo(resource $handle)

Writes out the content portion of the mime part based on the headers that
are set on the part, taking care of character/content-transfer encoding.



* Visibility: **protected**


#### Arguments
* $handle **resource**



### writeTo

    mixed ZBateson\MailMimeParser\MimePart::writeTo(resource $handle)

Writes out the MimePart to the passed resource.

Takes care of character and content transfer encoding on the output based
on what headers are set.

* Visibility: **protected**


#### Arguments
* $handle **resource**


