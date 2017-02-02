ZBateson\MailMimeParser\Message\Writer\MessageWriter
===============

Writes out a message in a mail-compliant format.

Provides a way of writing out a ZBateson\MailMimeParser\Message object to a
resource handle.


* Class name: MessageWriter
* Namespace: ZBateson\MailMimeParser\Message\Writer
* Parent class: [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)





Properties
----------


### $defaultStreamFilterParams

    private array $defaultStreamFilterParams = array('line-length' => 76, 'line-break-chars' => "\r\n")





* Visibility: **private**
* This property is **static**.


### $typeToEncodingMap

    private array $typeToEncodingMap = array('quoted-printable' => 'convert.quoted-printable-encode', 'base64' => 'convert.base64-encode', 'x-uuencode' => 'mailmimeparser-uuencode')





* Visibility: **private**
* This property is **static**.


Methods
-------


### writeBoundary

    mixed ZBateson\MailMimeParser\Message\Writer\MessageWriter::writeBoundary(resource $handle, string $boundary, integer $numLinesBefore, boolean $isEnd)

Writes out a mime boundary to the passed $handle optionally writing out a
number of empty lines before it.



* Visibility: **protected**


#### Arguments
* $handle **resource**
* $boundary **string**
* $numLinesBefore **integer**
* $isEnd **boolean**



### recursiveWriteParts

    boolean ZBateson\MailMimeParser\Message\Writer\MessageWriter::recursiveWriteParts(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Writes out headers and content for the passed MimePart, then loops over
its child parts calling recursiveWriteParts on each part.



* Visibility: **protected**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)** - &lt;p&gt;the current part to write out&lt;/p&gt;
* $handle **resource** - &lt;p&gt;the handle to write out to&lt;/p&gt;



### writeMessageTo

    mixed ZBateson\MailMimeParser\Message\Writer\MessageWriter::writeMessageTo(\ZBateson\MailMimeParser\Message $message, resource $handle)

Saves the message as a MIME message to the passed resource handle.



* Visibility: **public**


#### Arguments
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**
* $handle **resource**



### getSignableBody

    string ZBateson\MailMimeParser\Message\Writer\MessageWriter::getSignableBody(\ZBateson\MailMimeParser\Message $message)

Returns the content part of a signed message for a signature to be
calculated on the message.



* Visibility: **public**


#### Arguments
* $message **[ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message)**



### getInstance

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::getInstance()

Returns the singleton instance for the class, instantiating it if not
already created.



* Visibility: **public**
* This method is **static**.
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)




### writePartHeadersTo

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::writePartHeadersTo(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Writes out the headers of the passed MimePart and follows them with an
empty line.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**



### setCharsetStreamFilterOnPartStream

    resource ZBateson\MailMimeParser\Message\Writer\MimePartWriter::setCharsetStreamFilterOnPartStream(\ZBateson\MailMimeParser\Message\MimePart $part)

Sets up a mailmimeparser-encode stream filter on the content resource
handle of the passed MimePart if applicable and returns a reference to
the filter.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### setTransferEncodingFilterOnStream

    resource ZBateson\MailMimeParser\Message\Writer\MimePartWriter::setTransferEncodingFilterOnStream(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle, \ZBateson\MailMimeParser\Stream\StreamLeftover $leftovers)

Appends a stream filter on the passed MimePart's content resource handle
based on the type of encoding for the passed part.

Unfortunately PHP seems to error out allocating memory for
stream_filter_make_writable in Base64EncodeStreamFilter using
STREAM_FILTER_WRITE, and HHVM doesn't seem to remove the filter properly
for STREAM_FILTER_READ, so the function appends a read filter on
$fromHandle if running through 'php', and a write filter on $toHandle if
using HHVM.

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**
* $leftovers **[ZBateson\MailMimeParser\Stream\StreamLeftover](ZBateson-MailMimeParser-Stream-StreamLeftover)**



### filterTextBeforeCopying

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::filterTextBeforeCopying(string $read, boolean $first, string $lastChars)

Filters out single line feed (CR or LF) characters from text input and
replaces them with CRLF, assigning the result to $read.  Also trims out
any starting and ending CRLF characters in the stream.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $read **string** - &lt;p&gt;the read string, and where the result will be written
       to&lt;/p&gt;
* $first **boolean** - &lt;p&gt;set to true if this is the first set of read
characters from the stream (ltrims CRLF)&lt;/p&gt;
* $lastChars **string** - &lt;p&gt;contains any CRLF characters from the last $read
line if it ended with a CRLF (because they&#039;re trimmed from the
end, and get prepended to $read).&lt;/p&gt;



### copyContentStream

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::copyContentStream(\ZBateson\MailMimeParser\Message\MimePart $part, resource $fromHandle, resource $toHandle)

Copies the content of the $fromHandle stream into the $toHandle stream,
maintaining the current read position in $fromHandle.  The passed
MimePart is where $fromHandle originated after setting up filters on
$fromHandle.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $fromHandle **resource**
* $toHandle **resource**



### writePartContentTo

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::writePartContentTo(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Writes out the content portion of the mime part based on the headers that
are set on the part, taking care of character/content-transfer encoding.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**



### writePartTo

    mixed ZBateson\MailMimeParser\Message\Writer\MimePartWriter::writePartTo(\ZBateson\MailMimeParser\Message\MimePart $part, resource $handle)

Writes out the MimePart to the passed resource.

Takes care of character and content transfer encoding on the output based
on what headers are set.

* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Message\Writer\MimePartWriter](ZBateson-MailMimeParser-Message-Writer-MimePartWriter)


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**
* $handle **resource**


