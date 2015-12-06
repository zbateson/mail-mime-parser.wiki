ZBateson\MailMimeParser\Header\Consumer\CommentConsumer
===============

Consumes all tokens within parentheses as comments.

Parenthetical comments in mime-headers can be nested within one
another.  The outer-level continues after an inner-comment ends.
Additionally, quoted-literals may exist with comments as well meaning
a parenthesis inside a quoted string would not begin or end a comment
section.

In order to satisfy these specifications, CommentConsumer inherits
from GenericConsumer which defines CommentConsumer and
QuotedStringConsumer as sub-consumers.

Examples:
X-Mime-Header: Some value (comment)
X-Mime-Header: Some value (comment (nested comment) still in comment)
X-Mime-Header: Some value (comment "and part of original ) comment" -
     still a comment)


* Class name: CommentConsumer
* Namespace: ZBateson\MailMimeParser\Header\Consumer
* Parent class: [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer.md)





Properties
----------


### $consumerService

    protected \ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService





* Visibility: **protected**


### $partFactory

    protected \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory





* Visibility: **protected**


Methods
-------


### getTokenSeparators

    array<mixed,string> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getTokenSeparators()

Returns an array of regular expression separators specific to this
consumer.  The returned patterns are used to split the header value into
tokens for the consumer to parse into parts.

Each array element makes part of a generated regular expression that is
used in a call to preg_split().  RegEx patterns can be used, and care
should be taken to escape special characters.

* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)




### isStartToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::isStartToken(string $token)

Returns true if the passed string token marks the beginning marker for
the current consumer.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $token **string** - &lt;p&gt;the current token&lt;/p&gt;



### isEndToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::isEndToken(string $token)

Returns true if the passed string token marks the end marker for the
current consumer.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $token **string** - &lt;p&gt;the current token&lt;/p&gt;



### getPartForToken

    \ZBateson\MailMimeParser\Header\Part\HeaderPart ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getPartForToken(string $token, boolean $isLiteral)

Constructs and returns a \ZBateson\MailMimeParser\Header\Part\HeaderPart
for the passed string token.  If the token should be ignored, the
function must return null.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $token **string** - &lt;p&gt;the token&lt;/p&gt;
* $isLiteral **boolean** - &lt;p&gt;set to true if the token represents a literal -
e.g. an escaped token&lt;/p&gt;



### advanceToNextToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::advanceToNextToken(\Iterator $tokens, boolean $isStartToken)

Determines if the iterator should be advanced to the next token after
reading tokens or finding a start token.

The default implementation will advance for a start token, but not
advance on the end token of the current consumer, allowing the end token
to be passed up to a higher-level consumer.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $tokens **Iterator**
* $isStartToken **boolean**



### processParts

    array<mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::processParts(array<mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts)

Performs any final processing on the array of parsed parts before
returning it to the consumer client.

The default implementation simply returns the passed array.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**



### getSubConsumers

    array<mixed,\ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getSubConsumers()

Called during construction to set up the list of sub-consumers that will
take control from this consumer should a token match a sub-consumer's
start token.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)




### filterIgnoredSpaces

    array<mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::filterIgnoredSpaces(array<mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts)

Filters out ignorable spaces between parts in the passed array.

Spaces with parts on either side of it that specify they can be ignored
are filtered out.  filterIgnoredSpaces is called from within
processParts, and if needed by an implementing class that overrides
processParts, must be specifically called.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer.md)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**



### __construct

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::__construct(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory)

Initializes the instance.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService.md)**
* $partFactory **[ZBateson\MailMimeParser\Header\Part\HeaderPartFactory](ZBateson-MailMimeParser-Header-Part-HeaderPartFactory.md)**



### getInstance

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getInstance(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory)

Returns the singleton instance for the class.



* Visibility: **public**
* This method is **static**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService.md)**
* $partFactory **[ZBateson\MailMimeParser\Header\Part\HeaderPartFactory](ZBateson-MailMimeParser-Header-Part-HeaderPartFactory.md)**



### __invoke

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::__invoke(string $value)

Invokes parsing of a header's value into header parts.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $value **string** - &lt;p&gt;the raw header value&lt;/p&gt;



### getAllConsumers

    array<mixed,\ZBateson\MailMimeParser\Header\AbstractConsumer> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getAllConsumers()

Returns this consumer and all unique sub consumers.

Loops into the sub-consumers (and their sub-consumers, etc...) finding
all unique consumers, and returns them in an array.

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)




### parseRawValue

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::parseRawValue(string $value)

Called by __invoke to parse the raw header value into header parts.

Calls splitTokens to split the value into token part strings, then calls
parseParts to parse the returned array.

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $value **string**



### getAllTokenSeparators

    array<mixed,string> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getAllTokenSeparators()

Returns a list of regular expression markers for this consumer and all
sub-consumers by calling 'getTokenSeparators'.

.

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)




### getTokenSplitPattern

    string ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getTokenSplitPattern()

Returns a regex pattern used to split the input header string.  The
default implementation calls getAllTokenSeparators and implodes the
returned array with the regex OR '|' character as its glue.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)




### splitRawValue

    array ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::splitRawValue(string $rawValue)

Returns an array of split tokens from the input string.

The method calls preg_split using getTokenSplitPattern.  The split
array will not contain any empty parts and will contain the markers.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $rawValue **string** - &lt;p&gt;the raw string&lt;/p&gt;



### getTokenParts

    array<mixed,\ZBateson\MailMimeParser\Header\Consumer\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getTokenParts(\Iterator $tokens)

Returns an array of \ZBateson\MailMimeParser\Header\Part\HeaderPart for
the current token on the iterator.

If the current token is a start token from a sub-consumer, the sub-
consumer's parseTokensIntoParts method is called.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $tokens **Iterator**



### parseTokensIntoParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::parseTokensIntoParts(\Iterator $tokens)

Iterates over the passed token Iterator and returns an array of parsed
\ZBateson\MailMimeParser\Header\Part\HeaderPart objects.

The method checks each token to see if the token matches a sub-consumer's
start token, or if it matches the current consumer's end token to stop
processing.

If a sub-consumer's start token is matched, the sub-consumer is invoked
and its returned parts are merged to the current consumer's header parts.

After all tokens are read and an array of Header\Parts are constructed,
the array is passed to AbstractConsumer::processParts for any final
processing.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer.md)


#### Arguments
* $tokens **Iterator** - &lt;p&gt;an iterator over a string of tokens&lt;/p&gt;


