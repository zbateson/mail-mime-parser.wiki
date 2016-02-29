ZBateson\MailMimeParser\NonMimePart
===============

Represents part of a non-mime message.  The part could either be a plain text
part or a uuencoded attachment and could be extended for other pre-mime
message encoding types.

This allows clients to handle all messages as mime messages by providing a
Content-Type header.  NonMimePart returns text/plain.


* Class name: NonMimePart
* Namespace: ZBateson\MailMimeParser
* Parent class: [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)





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


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\MimePart::__construct(\ZBateson\MailMimeParser\Header\HeaderFactory $headerFactory)

Sets up class dependencies.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\MimePart](ZBateson-MailMimeParser-MimePart)


#### Arguments
* $headerFactory **[ZBateson\MailMimeParser\Header\HeaderFactory](ZBateson-MailMimeParser-Header-HeaderFactory)**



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



