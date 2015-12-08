### Parsing a stream

To parse a mime stream using zbateson/mail-mime-parser, create a [ZBateson\MailMimeParser\MailMimeParser](ZBateson-MailMimeParser-MailMimeParser) object and call parse, passing it a resource handle.  The MailMimeParser::parse() method returns a [ZBateson\MailMimeParser\Message](ZBateson-MailMimeParser-Message) object representing the parsed mime message.
 
```php
// $resource = fopen('my-file.mime', 'r');
// ...
$parser = new \ZBateson\MailMimeParser\MailMimeParser();
$message = $parser->parse($resource);     // returns a ZBateson\MailMimeParser\Message
```

If the stream is an opened SMTP connection, pass true as the second parameter to parse() -- MailMimeParser will read until it finds a line composed of a single "." character.

```php
$parser = new \ZBateson\MailMimeParser\MailMimeParser();
$message = $parser->parse($resource, true);
```

### Message headers

Headers are represented by [ZBateson\MailMimeParser\Header\AbstractHeader](ZBateson-MailMimeParser-Header-AbstractHeader) and sub-classes depending on the type of header.  In general:

* [AddressHeader](ZBateson-MailMimeParser-Header-AddressHeader) is returned for headers consisting of addresses and address groups (e.g. From, To, Cc, etc...)
* [DateHeader](ZBateson-MailMimeParser-Header-DateHeader) parses header values into a DateTime object (e.g. a Date header)
* [ParameterHeader](ZBateson-MailMimeParser-Header-ParameterHeader) represents headers consisting of multiple name/values (e.g. Content-Type)
* [GenericHeader](ZBateson-MailMimeParser-Header-GenericHeader) is used for any other header

To retrieve an AbstractHeader object, call Message::getHeader().

```php
// $message = $parser->parse($resource);
// ...
$to = $message->getHeader('To');     // would return a ZBateson\MailMimeParser\Header\AddressHeader
if ($to->hasAddress('someone@example.com')) {
    // ...
}
```

For convenience, Message::getHeaderValue() can be used to retrieve the value of a header (for multi-part headers like email addresses, the first part's value is returned).

```php
$contentType = $message->getHeaderValue('Content-Type');
```

In addtion, Message::getHeaderParameter() can be used as a convenience method to retrieve the value of parameter part of a ParameterHeader, for example:

```php
// 3rd parameter optionally defines a default return value
$charset = $message->getHeaderParameter('Content-Type', 'charset', 'us-ascii');
// as opposed to
$parameterHeader = $message->getHeader('Content-Type');
$charset = $parameterHeader->getValueFor('charset', 'us-ascii');    // 2nd parameter also optional
```

### Mime message parts (text, html and other attachments)

Essentially, the \ZBateson\MailMimeParser\Message object returned is itself a sub-class of \ZBateson\MailMimeParser\MimePart.  The difference between them is: MimeParts can only be added to a Message.

All parsed mime parts, and deeper mime parts, are added to the Message as attachment parts for convenience, rather than mimic the original structure of the mime-formatted message however it's sent.

The Message provides convenience methods for accessing attachment parts, and the main message body (text and/or HTML):
* [Message::getTextPart()](ZBateson-MailMimeParser-Message#gettextpart)
* [Message::getHtmlPart()](ZBateson-MailMimeParser-Message#gethtmlpart)
* [Message::getAttachmentPart()](ZBateson-MailMimeParser-Message#getattachmentpart)
* [Message::getAllAttachmentParts()](ZBateson-MailMimeParser-Message#getallattachmentparts)

The MimePart defines header functions and stream functions, e.g.
* [MimePart::getContentResourceHandle()](ZBateson-MailMimeParser-MimePart#getcontentresourcehandle)
* [MimePart::getHeader()](ZBateson-MailMimeParser-MimePart#getheader)
* [MimePart::getHeaderValue()](ZBateson-MailMimeParser-MimePart#getheadervalue)
* [MimePart::getHeaderParameter()](ZBateson-MailMimeParser-MimePart#getheaderparameter)

```php
// $message = $parser->parse($resource);
// ...
$att = $message->getAttachmentPart(0);
echo $att->getHeader('Content-Type');
echo stream_get_contents($att->getContentResourceHandle());
```

### Reading text and html parts

As a convenient way of reading the text and HTML parts of a Message, use [Message::getTextStream()](ZBateson-MailMimeParser-Message#gettextstream) and [Message::getHtmlStream()](ZBateson-MailMimeParser-Message#gethtmlstream).

```php
// $message = $parser->parse($resource);
// ...
$txtHandle = $message->getTextStream();
echo stream_get_contents($txtHandle);
$htmlHandle = $message->getHtmlStream();
echo stream_get_contents($htmlHandle);
```

