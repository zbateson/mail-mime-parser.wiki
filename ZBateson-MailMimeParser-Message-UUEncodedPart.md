ZBateson\MailMimeParser\Message\UUEncodedPart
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
* Namespace: ZBateson\MailMimeParser\Message
* Parent class: [ZBateson\MailMimeParser\Message\NonMimePart](ZBateson-MailMimeParser-Message-NonMimePart)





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

    protected \ZBateson\MailMimeParser\Message\MimePart $parent





* Visibility: **protected**


### $handle

    protected resource $handle





* Visibility: **protected**


### $originalStreamHandle

    protected mixed $originalStreamHandle





* Visibility: **protected**


### $parts

    protected array<mixed,\ZBateson\MailMimeParser\Message\MimePart> $parts = array()





* Visibility: **protected**


### $partWriter

    protected \ZBateson\MailMimeParser\Message\Writer\MimePartWriter $partWriter = null





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Message\MimePart::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory, \ZBateson\MailMimeParser\Message\Writer\MimePartWriter $partWriter)

Sets up class dependencies.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**
* $partWriter **[ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)**



### getUnixFileMode

    integer ZBateson\MailMimeParser\Message\UUEncodedPart::getUnixFileMode()

Returns the file mode included in the uuencoded header for this part.



* Visibility: **public**




### getFilename

    string ZBateson\MailMimeParser\Message\UUEncodedPart::getFilename()

Returns the filename included in the uuencoded header for this part.



* Visibility: **public**




### __destruct

    mixed ZBateson\MailMimeParser\Message\MimePart::__destruct()

Closes the attached resource handle.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### addPart

    mixed ZBateson\MailMimeParser\Message\MimePart::addPart(\ZBateson\MailMimeParser\Message\MimePart $part, integer $position)

Registers the passed part as a child of the current part.

If the $position parameter is non-null, adds the part at the passed
position index.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $position **integer**



### removePart

    integer ZBateson\MailMimeParser\Message\MimePart::removePart(\ZBateson\MailMimeParser\Message\MimePart $part)

Removes the child part from this part and returns its position or
null if it wasn't found.

Note that if the part is not a direct child of this part, the returned
position is its index within its parent (calls removePart on its direct
parent).

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### removeAllParts

    mixed ZBateson\MailMimeParser\Message\MimePart::removeAllParts(\ZBateson\MailMimeParser\Message\PartFilter $filter)

Removes all parts that are matched by the passed PartFilter.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MimePart::getPart(integer $index, \ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns the part at the given 0-based index, or null if none is set.

Note that the first part returned is the current part itself.  This is
often desirable for queries with a PartFilter, e.g. looking for a
MimePart with a specific Content-Type that may be satisfied by the
current part.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $index **integer**
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getAllParts

    array<mixed,\ZBateson\MailMimeParser\Message\MimePart> ZBateson\MailMimeParser\Message\MimePart::getAllParts(\ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns the current part, all child parts, and child parts of all
children optionally filtering them with the provided PartFilter.

The first part returned is always the current MimePart.  This is often
desirable as it may be a valid MimePart for the provided PartFilter.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)** - &lt;p&gt;an optional filter&lt;/p&gt;



### getPartCount

    integer ZBateson\MailMimeParser\Message\MimePart::getPartCount(\ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns the total number of parts in this and all children.

Note that the current part is considered, so the minimum getPartCount is
1 without a filter.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getChild

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MimePart::getChild(integer $index, \ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns the direct child at the given 0-based index, or null if none is
set.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $index **integer**
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getChildParts

    array<mixed,\ZBateson\MailMimeParser\Message\MimePart> ZBateson\MailMimeParser\Message\MimePart::getChildParts(\ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns all direct child parts.

If a PartFilter is provided, the PartFilter is applied before returning.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getChildCount

    integer ZBateson\MailMimeParser\Message\MimePart::getChildCount(\ZBateson\MailMimeParser\Message\PartFilter $filter)

Returns the number of direct children under this part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $filter **[ZBateson\MailMimeParser\Message\PartFilter](ZBateson-MailMimeParser-Message-PartFilter)**



### getPartByMimeType

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MimePart::getPartByMimeType(string $mimeType, $index)

Returns the part associated with the passed mime type if it exists.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $mimeType **string**
* $index **mixed**



### getAllPartsByMimeType

    array<mixed,\ZBateson\MailMimeParser\Message\MimePart> ZBateson\MailMimeParser\Message\MimePart::getAllPartsByMimeType(string $mimeType)

Returns an array of all parts associated with the passed mime type if any
exist or null otherwise.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $mimeType **string**



### getCountOfPartsByMimeType

    integer ZBateson\MailMimeParser\Message\MimePart::getCountOfPartsByMimeType(string $mimeType)

Returns the number of parts matching the passed $mimeType



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $mimeType **string**



### hasContent

    boolean ZBateson\MailMimeParser\Message\MimePart::hasContent()

Returns true if there's a content stream associated with the part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### isMultiPart

    boolean ZBateson\MailMimeParser\Message\MimePart::isMultiPart()

Returns true if this part's mime type is multipart/*



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### isTextPart

    boolean ZBateson\MailMimeParser\Message\MimePart::isTextPart()

Returns true if this part's mime type is text/plain, text/html or has a
text/* and has a defined 'charset' attribute.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### attachContentResourceHandle

    mixed ZBateson\MailMimeParser\Message\MimePart::attachContentResourceHandle(resource $contentHandle)

Attaches the resource handle for the part's content.  The attached handle
is closed when the MimePart object is destroyed.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $contentHandle **resource**



### attachOriginalStreamHandle

    mixed ZBateson\MailMimeParser\Message\MimePart::attachOriginalStreamHandle(resource $handle)

Attaches the resource handle representing the original stream that
created this part (including any sub-parts).  The attached handle is
closed when the MimePart object is destroyed.

This stream is not modified or changed as the part is changed and is only
set during parsing in MessageParser.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $handle **resource**



### getOriginalStreamHandle

    resource ZBateson\MailMimeParser\Message\MimePart::getOriginalStreamHandle()

Returns a resource stream handle allowing a user to read the original
stream (including headers and child parts) that was used to create the
current part.

The part contains an original stream handle only if it was explicitly set
by a call to MimePart::attachOriginalStreamHandle.  MailMimeParser only
sets this during the parsing phase in MessageParser, and is not otherwise
changed or updated.  New parts added below this part, changed headers,
etc... would not be reflected in the returned stream handle.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### detachContentResourceHandle

    mixed ZBateson\MailMimeParser\Message\MimePart::detachContentResourceHandle()

Detaches the content resource handle from this part but does not close
it.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### setContent

    mixed ZBateson\MailMimeParser\Message\MimePart::setContent(string $string)

Sets the content of the part to the passed string (effectively creates
a php://temp stream with the passed content and calls
attachContentResourceHandle with the opened stream).



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $string **string**



### getContentResourceHandle

    resource ZBateson\MailMimeParser\Message\MimePart::getContentResourceHandle()

Returns the resource stream handle for the part's content or null if not
set.  rewind() is called on the stream before returning it.

The resource is automatically closed by MimePart's destructor and should
not be closed otherwise.

The returned resource handle is a stream with decoding filters appended
to it.  The attached filters are determined by looking at the part's
Content-Encoding header.  The following encodings are currently
supported:

- Quoted-Printable
- Base64
- X-UUEncode

UUEncode may be automatically attached for a message without a defined
Content-Encoding and Content-Type if it has a UUEncoded part to support
older non-mime message attachments.

In addition, character encoding for text streams is converted to UTF-8
if \ZBateson\MailMimeParser\Message\MimePart::isTextPart returns true.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### getContent

    string ZBateson\MailMimeParser\Message\MimePart::getContent()

Shortcut to reading stream content and assigning it to a string.  Returns
null if the part doesn't have a content stream.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### setRawHeader

    mixed ZBateson\MailMimeParser\Message\MimePart::setRawHeader(string $name, string $value)

Adds a header with the given $name and $value.

Creates a new \ZBateson\MailMimeParser\Header\AbstractHeader object and
registers it as a header.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $name **string**
* $value **string**



### removeHeader

    mixed ZBateson\MailMimeParser\Message\MimePart::removeHeader(string $name)

Removes the header with the given name



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $name **string**



### getHeader

    \ZBateson\MailMimeParser\Header\AbstractHeader ZBateson\MailMimeParser\Message\MimePart::getHeader(string $name)

Returns the AbstractHeader object for the header with the given $name

Note that mime headers aren't case sensitive.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $name **string**



### getHeaderValue

    string ZBateson\MailMimeParser\Message\MimePart::getHeaderValue(string $name, string $defaultValue)

Returns the string value for the header with the given $name.

Note that mime headers aren't case sensitive.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $name **string**
* $defaultValue **string**



### getHeaders

    array<mixed,\ZBateson\MailMimeParser\Header\AbstractHeader> ZBateson\MailMimeParser\Message\MimePart::getHeaders()

Returns the full array of headers for this part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)




### getHeaderParameter

    string ZBateson\MailMimeParser\Message\MimePart::getHeaderParameter(string $header, string $param, string $defaultValue)

Returns a parameter of the header $header, given the parameter named
$param.

Only headers of type
\ZBateson\MailMimeParser\Header\ParameterHeader have parameters.
Content-Type and Content-Disposition are examples of headers with
parameters. "Charset" is a common parameter of Content-Type.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $header **string**
* $param **string**
* $defaultValue **string**



### setParent

    mixed ZBateson\MailMimeParser\Message\MimePart::setParent(\ZBateson\MailMimeParser\Message\MimePart $part)

Sets the parent part.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### getParent

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message\MimePart::getParent()

Returns this part's parent.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)



