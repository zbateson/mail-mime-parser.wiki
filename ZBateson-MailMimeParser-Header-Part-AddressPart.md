ZBateson\MailMimeParser\Header\Part\AddressPart
===============

Holds a single address or name/address pair.

The name part of the address may be mime-encoded, but the email address part
can't be mime-encoded.  Any whitespace in the email address part is stripped
out.

A convenience method, getEmail, is provided for clarity -- but getValue
returns the email address as well.


* Class name: AddressPart
* Namespace: ZBateson\MailMimeParser\Header\Part
* Parent class: [ZBateson\MailMimeParser\Header\Part\ParameterPart](ZBateson-MailMimeParser-Header-Part-ParameterPart.md)





Properties
----------


### $name

    protected string $name





* Visibility: **protected**


### $mimePartPattern

    protected string $mimePartPattern = '=\?[A-Za-z\-0-9]+\?[QBqb]\?[^\?]+\?='





* Visibility: **protected**


### $canIgnoreSpacesBefore

    protected boolean $canIgnoreSpacesBefore = false





* Visibility: **protected**


### $canIgnoreSpacesAfter

    protected boolean $canIgnoreSpacesAfter = false





* Visibility: **protected**


### $value

    protected string $value





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Header\Part\LiteralPart::__construct(string $token)

Creates a LiteralPart out of the passed string token



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\LiteralPart](ZBateson-MailMimeParser-Header-Part-LiteralPart.md)


#### Arguments
* $token **string**



### getEmail

    string ZBateson\MailMimeParser\Header\Part\AddressPart::getEmail()

Returns the email address.



* Visibility: **public**




### getName

    string ZBateson\MailMimeParser\Header\Part\ParameterPart::getName()

Returns the name of the parameter.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\ParameterPart](ZBateson-MailMimeParser-Header-Part-ParameterPart.md)




### decodeMime

    string ZBateson\MailMimeParser\Header\Part\MimeLiteralPart::decodeMime(string $value)

Finds and replaces mime parts with their values.

The method splits the token value into an array on mime-part-patterns,
either replacing a mime part with its value by calling iconv_mime_decode
or converts the encoding on the text part by calling convertEncoding.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\MimeLiteralPart](ZBateson-MailMimeParser-Header-Part-MimeLiteralPart.md)


#### Arguments
* $value **string**



### ignoreSpacesBefore

    boolean ZBateson\MailMimeParser\Header\Part\HeaderPart::ignoreSpacesBefore()

Returns true if spaces before this part should be ignored.  True is only
returned for MimeLiterals if the part begins with a mime-encoded string,
Tokens if the Token's value is a single space, and for CommentParts.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)




### ignoreSpacesAfter

    boolean ZBateson\MailMimeParser\Header\Part\HeaderPart::ignoreSpacesAfter()

Returns true if spaces after this part should be ignored.  True is only
returned for MimeLiterals if the part ends with a mime-encoded string
Tokens if the Token's value is a single space, and for CommentParts.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)




### getValue

    string ZBateson\MailMimeParser\Header\Part\HeaderPart::getValue()

Returns the part's value.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)




### __toString

    string ZBateson\MailMimeParser\Header\Part\HeaderPart::__toString()

Returns the value of the part (which is a string).



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)




### convertEncoding

    string ZBateson\MailMimeParser\Header\Part\HeaderPart::convertEncoding(string $str)

Ensures the encoding of the passed string is set to UTF-8.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)


#### Arguments
* $str **string**


