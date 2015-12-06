ZBateson\MailMimeParser\Header\Part\Token
===============

Holds a string value token that will require additional processing by a
consumer prior to returning to a client.

A Token is meant to hold a value for further processing -- for instance when
consuming an address list header (like From or To) -- before it's known what
type of HeaderPart it is (could be an email address, could be a name, or
could be a group.)


* Class name: Token
* Namespace: ZBateson\MailMimeParser\Header\Part
* Parent class: [ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart.md)





Properties
----------


### $value

    protected string $value





* Visibility: **protected**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Header\Part\Token::__construct(string $value)

Initializes a token.



* Visibility: **public**


#### Arguments
* $value **string** - &lt;p&gt;the token&#039;s value&lt;/p&gt;



### isSpace

    boolean ZBateson\MailMimeParser\Header\Part\Token::isSpace()

Returns true if the value of the token is equal to a single space.



* Visibility: **public**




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


