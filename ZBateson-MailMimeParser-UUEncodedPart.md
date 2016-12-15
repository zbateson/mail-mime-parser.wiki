ZBateson\MailMimeParser\UUEncodedPart
===============

A specialized NonMimePart representing a uuencoded part.

This represents part of a message that is not a mime message.  A multi-part
mime message may have a part with a Content-Transfer-Encoding of x-uuencode
but that would be represented by a normal MimePart.

UUEncodedPart extends NonMimePart to return a Content-Transfer-Encoding of
x-uuencode, a Content-Type of application-octet-stream, and a
Content-Disposition of 'attachment'.  It also expects a mode and filename to
initialize it, and adds 'filename' parts to the Content-Disposition and
'name' to Content-Type.


* Class name: UUEncodedPart
* Namespace: ZBateson\MailMimeParser
* Parent class: [ZBateson\MailMimeParser\NonMimePart](ZBateson-MailMimeParser-NonMimePart)





Properties
----------


### $mode

    protected integer $mode = null





* Visibility: **protected**


### $filename

    protected string $filename = null





* Visibility: **protected**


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
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**



### getUnixFileMode

    integer ZBateson\MailMimeParser\UUEncodedPart::getUnixFileMode()

Returns the file mode included in the uuencoded header for this part.



* Visibility: **public**




### getFilename

    string ZBateson\MailMimeParser\UUEncodedPart::getFilename()

Returns the filename included in the uuencoded header for this part.



* Visibility: **public**




### __destruct

    mixed ZBateson\MailMimeParser\MimePart::__destruct()

Closes the attached resource handle.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### addPart

    mixed ZBateson\MailMimeParser\MimePart::addPart(\ZBateson\MailMimeParser\MimePart $part)

Adds the passed part to the parts array, and registers non-attachment/
non-multipart parts by their content type.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### removePart

    mixed ZBateson\MailMimeParser\MimePart::removePart(\ZBateson\MailMimeParser\MimePart $part)

Unregisters the child part from this part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getPart(integer $index)

Returns the non-text, non-HTML part at the given 0-based index, or null
if none is set.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $index **integer**



### getAllParts

    array<mixed,\ZBateson\MailMimeParser\MimePart> ZBateson\MailMimeParser\MimePart::getAllParts()

Returns all attachment parts.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### getPartCount

    integer ZBateson\MailMimeParser\MimePart::getPartCount()

Returns the number of attachments available.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### getPartByMimeType

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getPartByMimeType(string $mimeType)

Returns the part associated with the passed mime type if it exists.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $mimeType **string**



### hasContent

    boolean ZBateson\MailMimeParser\MimePart::hasContent()

Returns true if there's a content stream associated with the part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### isMultiPart

    boolean ZBateson\MailMimeParser\MimePart::isMultiPart()

Returns true if this part's mime type is multipart/*



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### isTextPart

    boolean ZBateson\MailMimeParser\MimePart::isTextPart()

Returns true if this part's mime type is text/plain, text/html or has a
text/* and has a defined 'charset' attribute.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### attachContentResourceHandle

    mixed ZBateson\MailMimeParser\MimePart::attachContentResourceHandle(resource $contentHandle)

Attaches the resource handle for the part's content.  The attached handle
is closed when the MimePart object is destroyed.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $contentHandle **resource**



### detachContentResourceHandle

    mixed ZBateson\MailMimeParser\MimePart::detachContentResourceHandle()





* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### setContent

    mixed ZBateson\MailMimeParser\MimePart::setContent(string $string)

Sets the content of the part to the passed string (effectively creates
a php://temp stream with the passed content and calls
attachContentResourceHandle with the opened stream).



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $string **string**



### getContentResourceHandle

    resource ZBateson\MailMimeParser\MimePart::getContentResourceHandle()

Returns the resource stream handle for the part's content.

The resource is automatically closed by MimePart's destructor and should
not be closed otherwise.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### getContent

    string ZBateson\MailMimeParser\MimePart::getContent()

Shortcut to reading stream content and assigning it to a string.  Returns
null if the part doesn't have a content stream.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### setRawHeader

    mixed ZBateson\MailMimeParser\MimePart::setRawHeader(string $name, string $value)

Adds a header with the given $name and $value.

Creates a new \ZBateson\MailMimeParser\Header\AbstractHeader object and
registers it as a header.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $name **string**
* $value **string**



### removeHeader

    mixed ZBateson\MailMimeParser\MimePart::removeHeader(string $name)

Removes the header with the given name



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $name **string**



### getHeader

    \ZBateson\MailMimeParser\Header\AbstractHeader ZBateson\MailMimeParser\MimePart::getHeader(string $name)

Returns the AbstractHeader object for the header with the given $name

Note that mime headers aren't case sensitive.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $name **string**



### getHeaderValue

    string ZBateson\MailMimeParser\MimePart::getHeaderValue(string $name, string $defaultValue)

Returns the string value for the header with the given $name.

Note that mime headers aren't case sensitive.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $name **string**
* $defaultValue **string**



### getHeaders

    array<mixed,\ZBateson\MailMimeParser\Header\AbstractHeader> ZBateson\MailMimeParser\MimePart::getHeaders()

Returns the full array of headers for this part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### getHeaderParameter

    string ZBateson\MailMimeParser\MimePart::getHeaderParameter(string $header, string $param, string $defaultValue)

Returns a parameter of the header $header, given the parameter named
$param.

Only headers of type
\ZBateson\MailMimeParser\Header\ParameterHeader have parameters.
Content-Type and Content-Disposition are examples of headers with
parameters. "Charset" is a common parameter of Content-Type.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $header **string**
* $param **string**
* $defaultValue **string**



### setParent

    mixed ZBateson\MailMimeParser\MimePart::setParent(\ZBateson\MailMimeParser\MimePart $part)

Sets the parent part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getParent

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\MimePart::getParent()

Returns this part's parent.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### setCharsetStreamFilterOnStream

    resource ZBateson\MailMimeParser\MimePart::setCharsetStreamFilterOnStream(resource $handle)

Sets up a mailmimeparser-encode stream filter on the passed stream
resource handle if applicable and returns a reference to the filter.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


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
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $fromHandle **resource**
* $toHandle **resource**
* $leftovers **[ZBateson\MailMimeParser\Stream\StreamLeftover](ZBateson-MailMimeParser-Stream-StreamLeftover)**



### isUUEncoded

    boolean ZBateson\MailMimeParser\MimePart::isUUEncoded()

Returns true if the content-transfer-encoding header of the current part
is set to 'x-uuencode'.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### filterTextBeforeCopying

    mixed ZBateson\MailMimeParser\MimePart::filterTextBeforeCopying(string $read, boolean $first, string $lastChars)

Filters out single line feed (CR or LF) characters from text input and
replaces them with CRLF, assigning the result to $read.  Also trims out
any starting and ending CRLF characters in the stream.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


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
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $fromHandle **resource**
* $toHandle **resource**



### writeHeadersTo

    mixed ZBateson\MailMimeParser\MimePart::writeHeadersTo(resource $handle)

Writes out headers and follows them with an empty line.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $handle **resource**



### writeContentTo

    mixed ZBateson\MailMimeParser\MimePart::writeContentTo(resource $handle)

Writes out the content portion of the mime part based on the headers that
are set on the part, taking care of character/content-transfer encoding.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $handle **resource**



### writeTo

    mixed ZBateson\MailMimeParser\MimePart::writeTo(resource $handle)

Writes out the MimePart to the passed resource.

Takes care of character and content transfer encoding on the output based
on what headers are set.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $handle **resource**


