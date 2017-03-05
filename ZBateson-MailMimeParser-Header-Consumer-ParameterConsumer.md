ZBateson\MailMimeParser\Header\Consumer\ParameterConsumer
===============

Reads headers separated into parameters consisting of a main value, and
subsequent name/value pairs - for example text/html; charset=utf-8.

A ParameterConsumer's parts are separated by a semi-colon.  Its name/value
pairs are separated with an '=' character.

Parts may be mime-encoded entities.  Additionally, a value can be quoted and
comments may exist.


* Class name: ParameterConsumer
* Namespace: ZBateson\MailMimeParser\Header\Consumer
* Parent class: [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)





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
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)




### getPartForToken

    \ZBateson\MailMimeParser\Header\Part\HeaderPart ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getPartForToken(string $token, boolean $isLiteral)

Constructs and returns a \ZBateson\MailMimeParser\Header\Part\HeaderPart
for the passed string token.  If the token should be ignored, the
function must return null.

The default created part uses the instance's partFactory->newInstance
method.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $token **string** - &lt;p&gt;the token&lt;/p&gt;
* $isLiteral **boolean** - &lt;p&gt;set to true if the token represents a literal -
e.g. an escaped token&lt;/p&gt;



### getPartFor

    \ZBateson\MailMimeParser\Header\Part\MimeLiteralPart ZBateson\MailMimeParser\Header\Consumer\ParameterConsumer::getPartFor(string $strName, string $strValue)

Instantiates and returns either a MimeLiteralPart if $strName is empty,
or a ParameterPart otherwise.



* Visibility: **private**


#### Arguments
* $strName **string**
* $strValue **string**



### processTokenPart

    boolean ZBateson\MailMimeParser\Header\Consumer\ParameterConsumer::processTokenPart(string $tokenValue, array $combined, string $strName, string $strCat)

Handles parameter separator tokens during final processing.

If the end token is found, a new HeaderPart is assigned to the passed
$combined array.  If an '=' character is found, $strCat is assigned to
$strName and emptied.

Returns true if the token was processed, and false otherwise.

* Visibility: **private**


#### Arguments
* $tokenValue **string**
* $combined **array**
* $strName **string**
* $strCat **string**



### processParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::processParts(array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts)

Performs any final processing on the array of parsed parts before
returning it to the consumer client.

The default implementation simply returns the passed array.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**



### getSubConsumers

    array<mixed,\ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getSubConsumers()

Called during construction to set up the list of sub-consumers that will
take control from this consumer should a token match a sub-consumer's
start token.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)




### isEndToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::isEndToken(string $token)

Returns true if the passed string token marks the end marker for the
current consumer.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $token **string** - &lt;p&gt;the current token&lt;/p&gt;



### isStartToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::isStartToken(string $token)

Returns true if the passed string token marks the beginning marker for
the current consumer.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $token **string** - &lt;p&gt;the current token&lt;/p&gt;



### shouldAddSpace

    boolean ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::shouldAddSpace(\ZBateson\MailMimeParser\Header\Part\HeaderPart $nextPart, \ZBateson\MailMimeParser\Header\Part\HeaderPart $lastPart)

Returns true if a space should be added based on the passed last and next
parts.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)


#### Arguments
* $nextPart **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**
* $lastPart **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**



### addSpaceToRetParts

    mixed ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::addSpaceToRetParts(array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts, array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $retParts, integer $curIndex, \ZBateson\MailMimeParser\Header\Part\HeaderPart $spacePart, \ZBateson\MailMimeParser\Header\Part\HeaderPart $lastPart)

Loops over the $parts array from the current position, checks if the
space should be added, then adds it to $retParts and returns.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**
* $retParts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**
* $curIndex **integer**
* $spacePart **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**
* $lastPart **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**



### addSpaces

    mixed ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::addSpaces(array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts, array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $retParts, integer $curIndex, \ZBateson\MailMimeParser\Header\Part\HeaderPart $spacePart)

Checks if the passed space part should be added to the returned parts and
adds it.

Never adds a space if it's the first part, otherwise only add it if
either part isn't set to ignore the space

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**
* $retParts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**
* $curIndex **integer**
* $spacePart **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**



### isSpaceToken

    boolean ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::isSpaceToken(\ZBateson\MailMimeParser\Header\Part\HeaderPart $part)

Returns true if the passed HeaderPart is a Token instance and a space.



* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)


#### Arguments
* $part **[ZBateson\MailMimeParser\Header\Part\HeaderPart](ZBateson-MailMimeParser-Header-Part-HeaderPart)**



### filterIgnoredSpaces

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\GenericConsumer::filterIgnoredSpaces(array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> $parts)

Filters out ignorable spaces between parts in the passed array.

Spaces with parts on either side of it that specify they can be ignored
are filtered out.  filterIgnoredSpaces is called from within
processParts, and if needed by an implementing class that overrides
processParts, must be specifically called.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\GenericConsumer](ZBateson-MailMimeParser-Header-Consumer-GenericConsumer)


#### Arguments
* $parts **array&lt;mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart&gt;**



### __construct

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::__construct(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory)

Initializes the instance.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService)**
* $partFactory **[ZBateson\MailMimeParser\Header\Part\HeaderPartFactory](ZBateson-MailMimeParser-Header-Part-HeaderPartFactory)**



### getInstance

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getInstance(\ZBateson\MailMimeParser\Header\Consumer\ConsumerService $consumerService, \ZBateson\MailMimeParser\Header\Part\HeaderPartFactory $partFactory)

Returns the singleton instance for the class.



* Visibility: **public**
* This method is **static**.
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $consumerService **[ZBateson\MailMimeParser\Header\Consumer\ConsumerService](ZBateson-MailMimeParser-Header-Consumer-ConsumerService)**
* $partFactory **[ZBateson\MailMimeParser\Header\Part\HeaderPartFactory](ZBateson-MailMimeParser-Header-Part-HeaderPartFactory)**



### __invoke

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::__invoke(string $value)

Invokes parsing of a header's value into header parts.



* Visibility: **public**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $value **string** - &lt;p&gt;the raw header value&lt;/p&gt;



### getAllConsumers

    array<mixed,\ZBateson\MailMimeParser\Header\AbstractConsumer> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getAllConsumers()

Returns this consumer and all unique sub consumers.

Loops into the sub-consumers (and their sub-consumers, etc...) finding
all unique consumers, and returns them in an array.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)




### parseRawValue

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::parseRawValue(string $value)

Called by __invoke to parse the raw header value into header parts.

Calls splitTokens to split the value into token part strings, then calls
parseParts to parse the returned array.

* Visibility: **private**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $value **string**



### getAllTokenSeparators

    array<mixed,string> ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getAllTokenSeparators()

Returns a list of regular expression markers for this consumer and all
sub-consumers by calling 'getTokenSeparators'.

.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)




### getTokenSplitPattern

    string ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getTokenSplitPattern()

Returns a regex pattern used to split the input header string.  The
default implementation calls getAllTokenSeparators and implodes the
returned array with the regex OR '|' character as its glue.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)




### splitRawValue

    array ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::splitRawValue(string $rawValue)

Returns an array of split tokens from the input string.

The method calls preg_split using getTokenSplitPattern.  The split
array will not contain any empty parts and will contain the markers.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $rawValue **string** - &lt;p&gt;the raw string&lt;/p&gt;



### getConsumerTokenParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart>|array ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getConsumerTokenParts(\Iterator $tokens)

Iterates through this consumer's sub-consumers checking if the current
token triggers a sub-consumer's start token and passes control onto that
sub-consumer's parseTokenIntoParts.  If no sub-consumer is responsible
for the current token, calls getPartForToken and returns it in an array.



* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $tokens **Iterator**



### getTokenParts

    array<mixed,\ZBateson\MailMimeParser\Header\Part\HeaderPart>|array ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::getTokenParts(\Iterator $tokens)

Returns an array of \ZBateson\MailMimeParser\Header\Part\HeaderPart for
the current token on the iterator.

If the current token is a start token from a sub-consumer, the sub-
consumer's parseTokensIntoParts method is called.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $tokens **Iterator**



### advanceToNextToken

    mixed ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer::advanceToNextToken(\Iterator $tokens, boolean $isStartToken)

Determines if the iterator should be advanced to the next token after
reading tokens or finding a start token.

The default implementation will advance for a start token, but not
advance on the end token of the current consumer, allowing the end token
to be passed up to a higher-level consumer.

* Visibility: **protected**
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $tokens **Iterator**
* $isStartToken **boolean**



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
* This method is defined by [ZBateson\MailMimeParser\Header\Consumer\AbstractConsumer](ZBateson-MailMimeParser-Header-Consumer-AbstractConsumer)


#### Arguments
* $tokens **Iterator** - &lt;p&gt;an iterator over a string of tokens&lt;/p&gt;


