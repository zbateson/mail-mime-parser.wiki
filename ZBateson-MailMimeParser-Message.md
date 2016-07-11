ZBateson\MailMimeParser\Message
===============

A parsed mime message with optional mime parts depending on its type.

A mime message may have any number of mime parts, and each part may have any
number of sub-parts, etc...

A message is a specialized "mime part". Namely the message keeps hold of text
versus HTML parts (and associated streams for easy access), holds a stream
for the entire message and all its parts, and maintains parts and their
relationships.


* Class name: Message
* Namespace: ZBateson\MailMimeParser
* Parent class: [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)





Properties
----------


### $objectId

    protected string $objectId





* Visibility: **protected**


### $textPart

    protected \ZBateson\MailMimeParser\MimePart $textPart





* Visibility: **protected**


### $htmlPart

    protected \ZBateson\MailMimeParser\MimePart $htmlPart





* Visibility: **protected**


### $parts

    protected array<mixed,\ZBateson\MailMimeParser\MimePart> $parts = array()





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


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MimePart::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory)

Sets up class dependencies.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**



### getObjectId

    string ZBateson\MailMimeParser\Message::getObjectId()

Returns the unique object ID registered with the PartStreamRegistry
service object.



* Visibility: **public**




### isMessageTextPart

    boolean ZBateson\MailMimeParser\Message::isMessageTextPart(\ZBateson\MailMimeParser\MimePart $part)

Returns true if the $part should be assigned as this message's main
text part content.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### isMessageHtmlPart

    boolean ZBateson\MailMimeParser\Message::isMessageHtmlPart(\ZBateson\MailMimeParser\MimePart $part)

Returns true if the $part should be assigned as this message's main
html part content.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### addPart

    mixed ZBateson\MailMimeParser\Message::addPart(\ZBateson\MailMimeParser\MimePart $part)

Either adds the passed part to $this->textPart if its content type is
text/plain, to $this->htmlPart if it's text/html, or adds the part to the
parts array otherwise.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getTextPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getTextPart()

Returns the text part (or null if none is set.)



* Visibility: **public**




### getHtmlPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getHtmlPart()

Returns the HTML part (or null if none is set.)



* Visibility: **public**




### getAttachmentPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getAttachmentPart(integer $index)

Returns the non-text, non-HTML part at the given 0-based index, or null
if none is set.



* Visibility: **public**


#### Arguments
* $index **integer**



### getAllAttachmentParts

    array<mixed,\ZBateson\MailMimeParser\MimePart> ZBateson\MailMimeParser\Message::getAllAttachmentParts()

Returns all attachment parts.



* Visibility: **public**




### getAttachmentCount

    integer ZBateson\MailMimeParser\Message::getAttachmentCount()

Returns the number of attachments available.



* Visibility: **public**




### getTextStream

    resource ZBateson\MailMimeParser\Message::getTextStream()

Returns a resource handle where the text content can be read.



* Visibility: **public**




### getTextContent

    string ZBateson\MailMimeParser\Message::getTextContent()

Returns the text content as a string.

Reads the entire stream content into a string and returns it.  Returns
null if the message doesn't have a text part.

* Visibility: **public**




### getHtmlStream

    resource ZBateson\MailMimeParser\Message::getHtmlStream()

Returns a resource handle where the HTML content can be read.



* Visibility: **public**




### getHtmlContent

    string ZBateson\MailMimeParser\Message::getHtmlContent()

Returns the HTML content as a string.

Reads the entire stream content into a string and returns it.  Returns
null if the message doesn't have an HTML part.

* Visibility: **public**




### isMime

    boolean ZBateson\MailMimeParser\Message::isMime()

Returns true if either a Content-Type or Mime-Version header are defined
in this Message.



* Visibility: **public**




### __destruct

    mixed ZBateson\MailMimeParser\MimePart::__destruct()

Closes the attached resource handle.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




### hasContent

    boolean ZBateson\MailMimeParser\MimePart::hasContent()

Returns true if there's a content stream associated with the part.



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



### getContentResourceHandle

    resource ZBateson\MailMimeParser\MimePart::getContentResourceHandle()

Returns the resource stream handle for the part's content.

The resource is automatically closed by MimePart's destructor and should
not be closed otherwise.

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



### getHeader

    \ZBateson\MailMimeParser\Header\Header ZBateson\MailMimeParser\MimePart::getHeader(string $name)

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



