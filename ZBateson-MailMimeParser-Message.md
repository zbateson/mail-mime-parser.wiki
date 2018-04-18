ZBateson\MailMimeParser\Message
===============

A parsed mime message with optional mime parts depending on its type.

A mime message may have any number of mime parts, and each part may have any
number of sub-parts, etc...


* Class name: Message
* Namespace: ZBateson\MailMimeParser
* Parent class: [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)





Properties
----------


### $objectId

    protected string $objectId





* Visibility: **protected**


### $mimePartFactory

    protected \ZBateson\MailMimeParser\Message\MimePartFactory $mimePartFactory





* Visibility: **protected**


### $messageWriter

    protected \ZBateson\MailMimeParser\Message\Writer\MessageWriter $messageWriter = null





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

    mixed ZBateson\MailMimeParser\Message\MimePart::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory, \ZBateson\MailMimeParser\Message\Writer\MimePartWriter $partWriter)

Sets up class dependencies.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**
* $partWriter **[ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)**



### getObjectId

    string ZBateson\MailMimeParser\Message::getObjectId()

Returns the unique object ID registered with the PartStreamRegistry
service object.



* Visibility: **public**




### getTextPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getTextPart(integer $index)

Returns the text/plain part at the given index (or null if not found.)



* Visibility: **public**


#### Arguments
* $index **integer**



### getTextPartCount

    integer ZBateson\MailMimeParser\Message::getTextPartCount()

Returns the number of text/plain parts in this message.



* Visibility: **public**




### getHtmlPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getHtmlPart($index)

Returns the text/html part at the given index (or null if not found.)



* Visibility: **public**


#### Arguments
* $index **mixed**



### getHtmlPartCount

    integer ZBateson\MailMimeParser\Message::getHtmlPartCount()

Returns the number of text/html parts in this message.



* Visibility: **public**




### getContentPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getContentPart()

Returns the content MimePart, which could be a text/plain part,
text/html part, multipart/alternative part, or null if none is set.

This function is deprecated in favour of getTextPart/getHtmlPart and
getPartByMimeType.

* Visibility: **public**




### getHandleForStringOrHandle

    resource ZBateson\MailMimeParser\Message::getHandleForStringOrHandle(resource|string $stringOrHandle)

Returns an open resource handle for the passed string or resource handle.

For a string, creates a php://temp stream and returns it.

* Visibility: **private**


#### Arguments
* $stringOrHandle **resource|string**



### getUniqueBoundary

    string ZBateson\MailMimeParser\Message::getUniqueBoundary(string $mimeType)

Creates and returns a unique boundary.



* Visibility: **private**


#### Arguments
* $mimeType **string** - &lt;p&gt;first 3 characters of a multipart type are used,
     e.g. REL for relative or ALT for alternative&lt;/p&gt;



### setMimeHeaderBoundaryOnPart

    mixed ZBateson\MailMimeParser\Message::setMimeHeaderBoundaryOnPart(\ZBateson\MailMimeParser\Message\MimePart $part, string $mimeType)

Creates a unique mime boundary and assigns it to the passed part's
Content-Type header with the passed mime type.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $mimeType **string**



### setMessageAsAlternative

    mixed ZBateson\MailMimeParser\Message::setMessageAsAlternative()

Sets this message to be a multipart/alternative message, making space for
a second content part.

Creates a content part and assigns the content stream from the message to
that newly created part.

* Visibility: **private**




### getContentPartContainerFromAlternative

    boolean|\ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getContentPartContainerFromAlternative(string $mimeType, \ZBateson\MailMimeParser\Message\MimePart $alternativePart)

Returns the direct child of $alternativePart containing a part of
$mimeType.

Used for alternative mime types that have a multipart/mixed or
multipart/related child containing a content part of $mimeType, where
the whole mixed/related part should be removed.

* Visibility: **private**


#### Arguments
* $mimeType **string** - &lt;p&gt;the content-type to find below $alternativePart&lt;/p&gt;
* $alternativePart **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)** - &lt;p&gt;The multipart/alternative part to look
under&lt;/p&gt;



### moveAllPartsAsAttachmentsExcept

    mixed ZBateson\MailMimeParser\Message::moveAllPartsAsAttachmentsExcept(\ZBateson\MailMimeParser\Message\MimePart $from, string $exceptMimeType)

Moves all parts under $from into this message except those with a
content-type equal to $exceptMimeType.  If the message is not a
multipart/mixed message, it is set to multipart/mixed first.



* Visibility: **private**


#### Arguments
* $from **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $exceptMimeType **string**



### removeAllContentPartsFromAlternative

    boolean ZBateson\MailMimeParser\Message::removeAllContentPartsFromAlternative(string $mimeType, \ZBateson\MailMimeParser\Message\MimePart $alternativePart, boolean $keepOtherContent)

Removes all parts of $mimeType from $alternativePart.

If $alternativePart contains a multipart/mixed or multipart/relative part
with other parts of different content-types, the multipart part is
removed, and parts of different content-types can optionally be moved to
the main message part.

* Visibility: **private**


#### Arguments
* $mimeType **string**
* $alternativePart **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $keepOtherContent **boolean**



### removeAllContentPartsByMimeType

    boolean ZBateson\MailMimeParser\Message::removeAllContentPartsByMimeType(string $mimeType, boolean $keepOtherContent)

Removes the content part of the message with the passed mime type.  If
there is a remaining content part and it is an alternative part of the
main message, the content part is moved to the message part.

If the content part is part of an alternative part beneath the message,
the alternative part is replaced by the remaining content part,
optionally keeping other parts if $keepOtherContent is set to true.

* Visibility: **protected**


#### Arguments
* $mimeType **string**
* $keepOtherContent **boolean**



### removePartByMimeType

    boolean ZBateson\MailMimeParser\Message::removePartByMimeType($mimeType, integer $index)

Removes the 'inline' part with the passed contentType, at the given index
defaulting to the first



* Visibility: **protected**


#### Arguments
* $mimeType **mixed**
* $index **integer**



### createAlternativeContentPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::createAlternativeContentPart(\ZBateson\MailMimeParser\Message\MimePart $contentPart)

Creates a new mime part as a multipart/alternative and assigns the passed
$contentPart as a part below it before returning it.



* Visibility: **private**


#### Arguments
* $contentPart **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### movePartContentAndChildrenToPart

    mixed ZBateson\MailMimeParser\Message::movePartContentAndChildrenToPart(\ZBateson\MailMimeParser\Message\MimePart $from, \ZBateson\MailMimeParser\Message\MimePart $to)

Copies type headers (Content-Type, Content-Disposition,
Content-Transfer-Encoding) from the $from MimePart to $to.  Attaches the
content resource handle of $from to $to, and loops over child parts,
removing them from $from and adding them to $to.



* Visibility: **private**


#### Arguments
* $from **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $to **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### replacePart

    mixed ZBateson\MailMimeParser\Message::replacePart(\ZBateson\MailMimeParser\Message\MimePart $part, \ZBateson\MailMimeParser\Message\MimePart $replacement)

Replaces the $part MimePart with $replacement.

Essentially removes $part from its parent, and adds $replacement in its
same position.  If $part is this Message, its type headers are moved from
this message to $replacement, the content resource is moved, and children
are assigned to $replacement.

* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $replacement **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### copyTypeHeadersFromPartToPart

    mixed ZBateson\MailMimeParser\Message::copyTypeHeadersFromPartToPart(\ZBateson\MailMimeParser\Message\MimePart $from, \ZBateson\MailMimeParser\Message\MimePart $to)

Copies Content-Type, Content-Disposition and Content-Transfer-Encoding
headers from the $from header into the $to header. If the Content-Type
header isn't defined in $from, defaults to text/plain and
quoted-printable.



* Visibility: **private**


#### Arguments
* $from **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $to **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### createNewContentPartFromPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::createNewContentPartFromPart(\ZBateson\MailMimeParser\Message\MimePart $part)

Creates a new content part from the passed part, allowing the part to be
used for something else (e.g. changing a non-mime message to a multipart
mime message).



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### setMessageAsMixed

    mixed ZBateson\MailMimeParser\Message::setMessageAsMixed()

Creates a new part out of the current contentPart and sets the message's
type to be multipart/mixed.



* Visibility: **private**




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
multipart/signed message



* Visibility: **public**


#### Arguments
* $body **string**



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

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getSignaturePart()

Returns the signed part or null if not set.



* Visibility: **public**




### getOriginalMessageStringForSignatureVerification

    string ZBateson\MailMimeParser\Message::getOriginalMessageStringForSignatureVerification()

Returns a string containing the original message's signed part, useful
for verifying the email.

If the signed part of the message ends in a final empty line, the line is
removed as it's considered part of the signature's mime boundary.  From
RFC-3156:

Note: The accepted OpenPGP convention is for signed data to end
with a <CR><LF> sequence.  Note that the <CR><LF> sequence
immediately preceding a MIME boundary delimiter line is considered
to be part of the delimiter in [3], 5.1.  Thus, it is not part of
the signed data preceding the delimiter line.  An implementation
which elects to adhere to the OpenPGP convention has to make sure
it inserts a <CR><LF> pair on the last line of the data to be
signed and transmitted (signed message and transmitted message
MUST be identical).

The additional line should be inserted by the signer -- for verification
purposes if it's missing, it would seem the content part would've been
signed without a last <CR><LF>.

* Visibility: **public**




### enforceMime

    mixed ZBateson\MailMimeParser\Message::enforceMime()

Enforces the message to be a mime message for a non-mime (e.g. uuencoded
or unspecified) message.  If the message has uuencoded attachments, sets
up the message as a multipart/mixed message and creates a content part.



* Visibility: **private**




### createMultipartRelatedPartForInlineChildrenOf

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::createMultipartRelatedPartForInlineChildrenOf(\ZBateson\MailMimeParser\Message\MimePart $parent)

Creates a multipart/related part out of 'inline' children of $parent and
returns it.



* Visibility: **private**


#### Arguments
* $parent **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### findOtherContentPartFor

    \ZBateson\MailMimeParser\MimeType ZBateson\MailMimeParser\Message::findOtherContentPartFor(string $mimeType)

Finds an alternative inline part in the message and returns it if one
exists.

If the passed $mimeType is text/plain, searches for a text/html part.
Otherwise searches for a text/plain part to return.

* Visibility: **private**


#### Arguments
* $mimeType **string**



### createContentPartForMimeType

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::createContentPartForMimeType(string $mimeType, string $charset)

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
$stringOrHandle is expected to be in UTF-8 regardless of the target
charset.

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
$stringOrHandle is expected to be in UTF-8 regardless of the target
charset.

* Visibility: **public**


#### Arguments
* $stringOrHandle **string|resource**
* $charset **string**



### removeTextPart

    boolean ZBateson\MailMimeParser\Message::removeTextPart($index)

Removes the text/plain part of the message at the passed index if one
exists.  Returns true on success.



* Visibility: **public**


#### Arguments
* $index **mixed**



### removeAllTextParts

    boolean ZBateson\MailMimeParser\Message::removeAllTextParts(boolean $keepOtherPartsAsAttachments)

Removes all text/plain inline parts in this message, optionally keeping
other inline parts as attachments on the main message (defaults to
keeping them).



* Visibility: **public**


#### Arguments
* $keepOtherPartsAsAttachments **boolean**



### removeHtmlPart

    boolean ZBateson\MailMimeParser\Message::removeHtmlPart($index)

Removes the html part of the message if one exists.  Returns true on
success.



* Visibility: **public**


#### Arguments
* $index **mixed**



### removeAllHtmlParts

    boolean ZBateson\MailMimeParser\Message::removeAllHtmlParts(boolean $keepOtherPartsAsAttachments)

Removes all text/html inline parts in this message, optionally keeping
other inline parts as attachments on the main message (defaults to
keeping them).



* Visibility: **public**


#### Arguments
* $keepOtherPartsAsAttachments **boolean**



### getAttachmentPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::getAttachmentPart(integer $index)

Returns the attachment part at the given 0-based index, or null if none
is set.



* Visibility: **public**


#### Arguments
* $index **integer**



### getAllAttachmentParts

    array<mixed,\ZBateson\MailMimeParser\Message\MimePart> ZBateson\MailMimeParser\Message::getAllAttachmentParts()

Returns all attachment parts.

Attachments are any non-multipart, non-signature and non inline text or
html part (a text or html part with a Content-Disposition set to
'attachment' is considered an attachment).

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

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::createPartForAttachment()

Creates and returns a MimePart for use with a new attachment part being
created.



* Visibility: **protected**




### addAttachmentPart

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::addAttachmentPart(string|\ZBateson\MailMimeParser\handle $stringOrHandle, \ZBateson\MailMimeParser\strubg $mimeType, string $filename, string $disposition)

Adds an attachment part for the passed raw data string or handle and
given parameters.



* Visibility: **public**


#### Arguments
* $stringOrHandle **string|ZBateson\MailMimeParser\handle**
* $mimeType **ZBateson\MailMimeParser\strubg**
* $filename **string**
* $disposition **string**



### addAttachmentPartFromFile

    \ZBateson\MailMimeParser\Message\MimePart ZBateson\MailMimeParser\Message::addAttachmentPartFromFile(string $file, string $mimeType, string $filename, string $disposition)

Adds an attachment part using the passed file.

Essentially creates a file stream and uses it.

* Visibility: **public**


#### Arguments
* $file **string**
* $mimeType **string**
* $filename **string**
* $disposition **string**



### getTextStream

    resource ZBateson\MailMimeParser\Message::getTextStream(integer $index)

Returns a resource handle where the 'inline' text/plain content at the
passed $index can be read or null if unavailable.



* Visibility: **public**


#### Arguments
* $index **integer**



### getTextContent

    string ZBateson\MailMimeParser\Message::getTextContent(integer $index)

Returns the content of the inline text/plain part at the given index.

Reads the entire stream content into a string and returns it.  Returns
null if the message doesn't have an inline text part.

* Visibility: **public**


#### Arguments
* $index **integer**



### getHtmlStream

    resource ZBateson\MailMimeParser\Message::getHtmlStream($index)

Returns a resource handle where the 'inline' text/html content at the
passed $index can be read or null if unavailable.



* Visibility: **public**


#### Arguments
* $index **mixed**



### getHtmlContent

    string ZBateson\MailMimeParser\Message::getHtmlContent(integer $index)

Returns the content of the inline text/html part at the given index.

Reads the entire stream content into a string and returns it.  Returns
null if the message doesn't have an inline html part.

* Visibility: **public**


#### Arguments
* $index **integer**



### isMime

    boolean ZBateson\MailMimeParser\Message::isMime()

Returns true if either a Content-Type or Mime-Version header are defined
in this Message.



* Visibility: **public**




### save

    mixed ZBateson\MailMimeParser\Message::save(resource $handle)

Saves the message as a MIME message to the passed resource handle.



* Visibility: **public**


#### Arguments
* $handle **resource**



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



