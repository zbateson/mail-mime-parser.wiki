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


### $contentPart

    protected \ZBateson\MailMimeParser\MimePart $contentPart





* Visibility: **protected**


### $signedSignaturePart

    protected \ZBateson\MailMimeParser\MimePart $signedSignaturePart





* Visibility: **protected**


### $signedMixedPart

    protected \ZBateson\MailMimeParser\MimePart $signedMixedPart





* Visibility: **protected**


### $attachmentParts

    protected array<mixed,\ZBateson\MailMimeParser\MimePart> $attachmentParts = array()





* Visibility: **protected**


### $mimePartFactory

    protected \ZBateson\MailMimeParser\MimePartFactory $mimePartFactory





* Visibility: **protected**


### $insertNewLineBeforeBoundary

    private boolean $insertNewLineBeforeBoundary = false





* Visibility: **private**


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


### from

    mixed ZBateson\MailMimeParser\Message::from(resource|string $handleOrString)

Convenience method to parse a handle or string into a Message without
requiring including MailMimeParser, instantiating it, and calling parse.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $handleOrString **resource|string** - &lt;p&gt;the resource handle to the input
       stream of the mime message, or a string containing a mime message&lt;/p&gt;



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




### addToAlternativeContentPartFromParsed

    boolean ZBateson\MailMimeParser\Message::addToAlternativeContentPartFromParsed(\ZBateson\MailMimeParser\MimePart $part)

Loops through the parts parents to find if it's an alternative part or
an attachment.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### addContentPartFromParsed

    boolean ZBateson\MailMimeParser\Message::addContentPartFromParsed(\ZBateson\MailMimeParser\MimePart $part)

Returns true if the $part should be assigned as this message's main
content part.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### addPart

    mixed ZBateson\MailMimeParser\MimePart::addPart(\ZBateson\MailMimeParser\MimePart $part)

Adds the passed part to the parts array, and registers non-attachment/
non-multipart parts by their content type.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getContentPartByMimeType

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getContentPartByMimeType(string $mimeType)

Returns the content part (or null) for the passed mime type looking at
the assigned content part, and if it's a multipart/alternative part,
looking to find an alternative part of the passed mime type.



* Visibility: **protected**


#### Arguments
* $mimeType **string**



### overrideAlternativeMessageContentFromContentPart

    mixed ZBateson\MailMimeParser\Message::overrideAlternativeMessageContentFromContentPart(\ZBateson\MailMimeParser\MimePart $part)

Sets the content of the message to the content of the passed part, for a
message with a multipart/alternative content type where the other part
has been removed, and this is the only remaining part.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### removePartFromAlternativeContentPart

    mixed ZBateson\MailMimeParser\Message::removePartFromAlternativeContentPart(\ZBateson\MailMimeParser\MimePart $part)

Removes the passed MimePart as a content part.  If there's a remaining
part, either sets the content on this message if the message itself is a
multipart/alternative message, or overrides the contentPart with the
remaining part.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### removeContentPartFromAlternative

    boolean ZBateson\MailMimeParser\Message::removeContentPartFromAlternative(string $contentType)

Loops over children of the content part looking for a part with the
passed mime type, then proceeds to remove it by calling
removePartFromAlternativeContentPart.



* Visibility: **private**


#### Arguments
* $contentType **string**



### removeContentPart

    boolean ZBateson\MailMimeParser\Message::removeContentPart(string $contentType)

Removes the content part of the message with the passed mime type.  If
there is a remaining content part and it is an alternative part of the
main message, the content part is moved to the message part.

If the content part is part of an alternative part beneath the message,
the alternative part is replaced by the remaining content part.

* Visibility: **protected**


#### Arguments
* $contentType **string**



### getTextPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getTextPart()

Returns the text part (or null if none is set.)



* Visibility: **public**




### getHtmlPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getHtmlPart()

Returns the HTML part (or null if none is set.)



* Visibility: **public**




### getHandleForStringOrHandle

    resource ZBateson\MailMimeParser\Message::getHandleForStringOrHandle(resource|string $stringOrHandle)

Returns an open resource handle for the passed string or resource handle.

For a string, creates a php://temp stream and returns it.

* Visibility: **private**


#### Arguments
* $stringOrHandle **resource|string**



### getUniqueBoundary

    string ZBateson\MailMimeParser\Message::getUniqueBoundary()

Creates and returns a unique boundary.



* Visibility: **private**




### setMimeHeaderBoundaryOnPart

    mixed ZBateson\MailMimeParser\Message::setMimeHeaderBoundaryOnPart(\ZBateson\MailMimeParser\MimePart $part, string $mimeType)

Creates a unique mime boundary and assigns it to the passed part's
Content-Type header with the passed mime type.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $mimeType **string**



### setMessageAsAlternative

    mixed ZBateson\MailMimeParser\Message::setMessageAsAlternative()

Sets this message to be a multipart/alternative message, making space for
another alternative content part.

Creates a content part and assigns the content stream from the message to
that newly created part.

* Visibility: **private**




### createAlternativeContentPart

    mixed ZBateson\MailMimeParser\Message::createAlternativeContentPart()

Creates a new mime part as a multipart/alternative, assigning it to
$this->contentPart.  Adds the current contentPart below the newly created
alternative part.



* Visibility: **private**




### copyTypeHeadersFromPartToPart

    mixed ZBateson\MailMimeParser\Message::copyTypeHeadersFromPartToPart(\ZBateson\MailMimeParser\MimePart $from, \ZBateson\MailMimeParser\MimePart $to)

Copies Content-Type, Content-Disposition and Content-Transfer-Encoding
headers from the $from header into the $to header. If the Content-Type
header isn't defined in $from, defaults to text/plain and
quoted-printable.



* Visibility: **private**


#### Arguments
* $from **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $to **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### createNewContentPartFromPart

    mixed ZBateson\MailMimeParser\Message::createNewContentPartFromPart(\ZBateson\MailMimeParser\MimePart $part)

Creates a new content part from the passed part, allowing the part to be
used for something else (e.g. changing a non-mime message to a multipart
mime message).



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### setMessageAsMixed

    mixed ZBateson\MailMimeParser\Message::setMessageAsMixed()

Creates a new part out of the current contentPart and sets the message's
type to be multipart/mixed.



* Visibility: **private**




### updateContentPartForSignedMessage

    mixed ZBateson\MailMimeParser\Message::updateContentPartForSignedMessage(\ZBateson\MailMimeParser\MimePart $messagePart)

Updates parents of the contentPart and any children, and sets
$this->contentPart to the passed $messagePart if the $this->contentPart
is set to $this



* Visibility: **private**


#### Arguments
* $messagePart **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### makeSpaceForMultipartSignedMessage

    mixed ZBateson\MailMimeParser\Message::makeSpaceForMultipartSignedMessage()

This function makes space by moving the main message part down one level.

The content-type, content-disposition and content-transfer-encoding
headers are copied from this message to the newly created part, the
resource handle is moved and detached, any attachments and content parts
with parents set to this message get their parents set to the newly
created part.

* Visibility: **private**




### createSignaturePart

    mixed ZBateson\MailMimeParser\Message::createSignaturePart(string $body)

Creates and returns a new MimePart for the signature part of a
multipart/signed message and assigns it to $this->signedSignaturePart.



* Visibility: **public**


#### Arguments
* $body **string**



### createMultipartMixedForSignedMessage

    mixed ZBateson\MailMimeParser\Message::createMultipartMixedForSignedMessage()

Creates a multipart/mixed MimePart assigns it to $this->signedMixedPart
if the message contains attachments.



* Visibility: **private**




### overwrite8bitContentEncoding

    mixed ZBateson\MailMimeParser\Message::overwrite8bitContentEncoding()

Loops over parts of this message and sets the content-transfer-encoding
header to quoted-printable for text/* mime parts, and to base64
otherwise for parts that are '8bit' encoded.

Used for multipart/signed messages which doesn't support 8bit transfer
encodings.

* Visibility: **private**




### ensureHtmlPartFirstForSignedMessage

    mixed ZBateson\MailMimeParser\Message::ensureHtmlPartFirstForSignedMessage()

Ensures a non-text part comes first in a signed multipart/alternative
message as some clients seem to prefer the first content part if the
client doesn't understand multipart/signed.



* Visibility: **private**




### setAsMultipartSigned

    mixed ZBateson\MailMimeParser\Message::setAsMultipartSigned(string $micalg, string $protocol)

Turns the message into a multipart/signed message, moving the actual
message into a child part, sets the content-type of the main message to
multipart/signed and adds a signature part as well.



* Visibility: **public**


#### Arguments
* $micalg **string** - &lt;p&gt;The Message Integrity Check algorithm being used&lt;/p&gt;
* $protocol **string** - &lt;p&gt;The mime-type of the signature body&lt;/p&gt;



### getSignaturePart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getSignaturePart()

Returns the signed part or null if not set.



* Visibility: **public**




### enforceMime

    mixed ZBateson\MailMimeParser\Message::enforceMime()

Enforces the message to be a mime message for a non-mime (e.g. uuencoded
or unspecified) message.  If the message has uuencoded attachments, sets
up the message as a multipart/mixed message and creates a content part.



* Visibility: **private**




### createContentPartForMimeType

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::createContentPartForMimeType(string $mimeType, string $charset)

Creates a new content part for the passed mimeType and charset, making
space by creating a multipart/alternative if needed



* Visibility: **private**


#### Arguments
* $mimeType **string**
* $charset **string**



### setContentPartForMimeType

    mixed ZBateson\MailMimeParser\Message::setContentPartForMimeType(string $mimeType, string|resource $stringOrHandle, string $charset)

Either creates a mime part or sets the existing mime part with the passed
mimeType to $strongOrHandle.



* Visibility: **protected**


#### Arguments
* $mimeType **string**
* $stringOrHandle **string|resource**
* $charset **string**



### setTextPart

    mixed ZBateson\MailMimeParser\Message::setTextPart(string|resource $stringOrHandle, string $charset)

Sets the text/plain part of the message to the passed $stringOrHandle,
either creating a new part if one doesn't exist for text/plain, or
assigning the value of $stringOrHandle to an existing text/plain part.

The optional $charset parameter is the charset for saving to.
$stringOrHandle is expected to be in UTF-8.

* Visibility: **public**


#### Arguments
* $stringOrHandle **string|resource**
* $charset **string**



### setHtmlPart

    mixed ZBateson\MailMimeParser\Message::setHtmlPart(string|resource $stringOrHandle, string $charset)

Sets the text/html part of the message to the passed $stringOrHandle,
either creating a new part if one doesn't exist for text/html, or
assigning the value of $stringOrHandle to an existing text/html part.

The optional $charset parameter is the charset for saving to.
$stringOrHandle is expected to be in UTF-8.

* Visibility: **public**


#### Arguments
* $stringOrHandle **string|resource**
* $charset **string**



### removeTextPart

    boolean ZBateson\MailMimeParser\Message::removeTextPart()

Removes the text part of the message if one exists.  Returns true on
success.



* Visibility: **public**




### removeHtmlPart

    boolean ZBateson\MailMimeParser\Message::removeHtmlPart()

Removes the html part of the message if one exists.  Returns true on
success.



* Visibility: **public**




### getAttachmentPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getAttachmentPart(integer $index)

Returns the non-content part at the given 0-based index, or null if none
is set.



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




### removeAttachmentPart

    mixed ZBateson\MailMimeParser\Message::removeAttachmentPart(integer $index)

Removes the attachment with the given index



* Visibility: **public**


#### Arguments
* $index **integer**



### createPartForAttachment

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::createPartForAttachment()

Creates and returns a MimePart for use with a new attachment part being
created.



* Visibility: **protected**




### addAttachmentPart

    mixed ZBateson\MailMimeParser\Message::addAttachmentPart(string|\ZBateson\MailMimeParser\handle $stringOrHandle, \ZBateson\MailMimeParser\strubg $mimeType, string $filename, string $disposition)

Adds an attachment part for the passed raw data string or handle and
given parameters.



* Visibility: **public**


#### Arguments
* $stringOrHandle **string|ZBateson\MailMimeParser\handle**
* $mimeType **ZBateson\MailMimeParser\strubg**
* $filename **string**
* $disposition **string**



### addAttachmentPartFromFile

    mixed ZBateson\MailMimeParser\Message::addAttachmentPartFromFile(string $file, string $mimeType, string $filename, string $disposition)

Adds an attachment part using the passed file.

Essentially creates a file stream and uses it.

* Visibility: **public**


#### Arguments
* $file **string**
* $mimeType **string**
* $filename **string**
* $disposition **string**



### getTextStream

    resource ZBateson\MailMimeParser\Message::getTextStream()

Returns a resource handle where the text content can be read or null if
unavailable.



* Visibility: **public**




### getTextContent

    string ZBateson\MailMimeParser\Message::getTextContent()

Returns the text content as a string.

Reads the entire stream content into a string and returns it.  Returns
null if the message doesn't have a text part.

* Visibility: **public**




### getHtmlStream

    resource ZBateson\MailMimeParser\Message::getHtmlStream()

Returns a resource handle where the HTML content can be read or null if
unavailable.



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




### writeBoundary

    mixed ZBateson\MailMimeParser\Message::writeBoundary(resource $handle, string $boundary, boolean $isEnd)

Writes out a mime boundary to the passed $handle



* Visibility: **private**


#### Arguments
* $handle **resource**
* $boundary **string**
* $isEnd **boolean**



### writePartBoundaries

    mixed ZBateson\MailMimeParser\Message::writePartBoundaries(resource $handle, \ZBateson\MailMimeParser\MimePart $part, \ZBateson\MailMimeParser\MimePart $parent, \ZBateson\MailMimeParser\MimePart $boundaryParent, string $boundary)

Writes out any necessary boundaries for the given $part if required based
on its $parent and $boundaryParent.

Also writes out end boundaries for the previous part if applicable.

* Visibility: **private**


#### Arguments
* $handle **resource**
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $parent **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $boundaryParent **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $boundary **string**



### writePartTo

    mixed ZBateson\MailMimeParser\Message::writePartTo(resource $handle, \ZBateson\MailMimeParser\MimePart $part, \ZBateson\MailMimeParser\MimePart $parent, \ZBateson\MailMimeParser\MimePart $boundaryParent)

Writes out the passed mime part, writing out any necessary mime
boundaries.



* Visibility: **private**


#### Arguments
* $handle **resource**
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $parent **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**
* $boundaryParent **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### getWriteParentForPart

    \ZBateson\MailMimeParser\MimePart ZBateson\MailMimeParser\Message::getWriteParentForPart(\ZBateson\MailMimeParser\MimePart $part)

Either returns $this for a non-text, non-html part, or returns
$this->contentPart.

Note that if Content-Disposition is set on the passed part, $this is
always returned.

* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)**



### writePartsTo

    mixed ZBateson\MailMimeParser\Message::writePartsTo(resource $handle, \Iterator $partsIter, \ZBateson\MailMimeParser\MimePart $curParent)

Loops over parts of the message and writes them as an email to the
provided $handle.

The function rewrites mime parts in a multipart-mime message to be either
alternatives of text/plain and text/html, or attachments because
MailMimeParser doesn't currently maintain the structure of the original
message.  This means other alternative parts would be dropped to
attachments, and multipart/related parts are completely ignored.

* Visibility: **protected**


#### Arguments
* $handle **resource** - &lt;p&gt;the handle to write out to&lt;/p&gt;
* $partsIter **Iterator** - &lt;p&gt;an Iterator for parts to save&lt;/p&gt;
* $curParent **[ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)** - &lt;p&gt;the current parent&lt;/p&gt;



### save

    mixed ZBateson\MailMimeParser\Message::save(resource $handle)

Saves the message as a MIME message to the passed resource handle.

The saved message is not guaranteed to be the same as the parsed message.
Namely, for mime messages anything that is not text/html or text/plain
will be moved into parts under the main 'message' as attachments, other
alternative parts are dropped, and multipart/related parts are ignored
(their contents are either moved under a multipart/alternative part or as
attachments below the main multipart/mixed message).

* Visibility: **public**


#### Arguments
* $handle **resource**



### getSignableBodyFromParts

    string ZBateson\MailMimeParser\Message::getSignableBodyFromParts(array $parts)

Writes out the content of the message into a string and returns it.



* Visibility: **private**


#### Arguments
* $parts **array**



### getSignableBody

    string ZBateson\MailMimeParser\Message::getSignableBody()

Returns the content part of a signed message for a signature to be
calculated on the message.



* Visibility: **public**




### __toString

    string ZBateson\MailMimeParser\Message::__toString()

Shortcut to call Message::save with a php://temp stream and return the
written email message as a string.



* Visibility: **public**




### __destruct

    mixed ZBateson\MailMimeParser\MimePart::__destruct()

Closes the attached resource handle.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)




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


