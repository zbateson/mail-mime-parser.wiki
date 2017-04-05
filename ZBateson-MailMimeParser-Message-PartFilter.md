ZBateson\MailMimeParser\Message\PartFilter
===============

Provides a way to define a filter of MimeParts for use in various calls to
add/remove MimeParts.

A PartFilter is defined as a set of properties in the class, set to either be
'included' or 'excluded'.  The filter is simplistic in that a property
defined as included must be set on a part for it to be passed, and an
excluded filter must not be set for the part to be passed.  There is no
provision for creating logical conditions.

The only property set by default is $signedpart, which defaults to
FILTER_EXCLUDE.

A PartFilter can be instantiated with an array of keys matching class
properties, and values to set them for convenience.

```php
$inlineParts = $message->getAllParts(new PartFilter([
    'multipart' => PartFilter::FILTER_INCLUDE,
    'headers' => [
        FILTER_EXCLUDE => [
            'Content-Disposition': 'attachment'
        ]
    ]
]));

$inlineTextPart = $message->getAllParts(PartFilter::fromInlineContentType('text/plain'));
```


* Class name: PartFilter
* Namespace: ZBateson\MailMimeParser\Message



Constants
----------


### FILTER_OFF

    const FILTER_OFF = 0





### FILTER_EXCLUDE

    const FILTER_EXCLUDE = 1





### FILTER_INCLUDE

    const FILTER_INCLUDE = 2





Properties
----------


### $multipart

    private integer $multipart = \ZBateson\MailMimeParser\Message\PartFilter::FILTER_OFF





* Visibility: **private**


### $textpart

    private integer $textpart = \ZBateson\MailMimeParser\Message\PartFilter::FILTER_OFF





* Visibility: **private**


### $signedpart

    private integer $signedpart = \ZBateson\MailMimeParser\Message\PartFilter::FILTER_EXCLUDE





* Visibility: **private**


### $headers

    private array<mixed,string[]> $headers = array()





* Visibility: **private**


### $defaultHeaderValues

    private array<mixed,string> $defaultHeaderValues = array('Content-Type' => 'text/plain', 'Content-Disposition' => 'inline')





* Visibility: **private**


Methods
-------


### fromContentType

    \ZBateson\MailMimeParser\Message\PartFilter ZBateson\MailMimeParser\Message\PartFilter::fromContentType(string $mimeType)

Convenience method to filter for a specific mime type.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $mimeType **string**



### fromInlineContentType

    \ZBateson\MailMimeParser\Message\PartFilter ZBateson\MailMimeParser\Message\PartFilter::fromInlineContentType(string $mimeType)

Convenience method to look for parts of a specific mime-type, and that
do not specifically have a Content-Disposition equal to 'attachment'.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $mimeType **string**



### fromDisposition

    \ZBateson\MailMimeParser\Message\PartFilter ZBateson\MailMimeParser\Message\PartFilter::fromDisposition(string $disposition, integer $multipart)

Convenience method to search for parts with a specific
Content-Disposition, optionally including multipart parts.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $disposition **string**
* $multipart **integer**



### __construct

    mixed ZBateson\MailMimeParser\Message\PartFilter::__construct(array $filter)

Constructs a PartFilter, optionally instantiating member variables with
values in the passed array.

The passed array must use keys equal to member variable names, e.g.
'multipart', 'textpart', 'signedpart' and 'headers'.

* Visibility: **public**


#### Arguments
* $filter **array**



### validateArgument

    mixed ZBateson\MailMimeParser\Message\PartFilter::validateArgument(string $name, string $value, array $valid)

Validates an argument passed to __set to insure it's set to a value in
$valid.



* Visibility: **private**


#### Arguments
* $name **string** - &lt;p&gt;Name of the member variable&lt;/p&gt;
* $value **string** - &lt;p&gt;The value to test&lt;/p&gt;
* $valid **array** - &lt;p&gt;an array of valid values&lt;/p&gt;



### setHeaders

    mixed ZBateson\MailMimeParser\Message\PartFilter::setHeaders(array $headers)

Sets the PartFilter's headers filter to the passed array after validating
it.



* Visibility: **public**


#### Arguments
* $headers **array**



### __set

    mixed ZBateson\MailMimeParser\Message\PartFilter::__set(string $name, integer|array $value)

Sets the member variable denoted by $name to the passed $value after
validating it.



* Visibility: **public**


#### Arguments
* $name **string**
* $value **integer|array**



### __isset

    boolean ZBateson\MailMimeParser\Message\PartFilter::__isset(string $name)

Returns true if the variable denoted by $name is a member variable of
PartFilter.



* Visibility: **public**


#### Arguments
* $name **string**



### __get

    mixed ZBateson\MailMimeParser\Message\PartFilter::__get(string $name)

Returns the value of the member variable denoted by $name



* Visibility: **public**


#### Arguments
* $name **string**



### failsMultiPartFilter

    boolean ZBateson\MailMimeParser\Message\PartFilter::failsMultiPartFilter(\ZBateson\MailMimeParser\Message\MimePart $part)

Returns true if the passed MimePart fails the filter's multipart filter
settings.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### failsTextPartFilter

    boolean ZBateson\MailMimeParser\Message\PartFilter::failsTextPartFilter(\ZBateson\MailMimeParser\Message\MimePart $part)

Returns true if the passed MimePart fails the filter's textpart filter
settings.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### failsSignedPartFilter

    boolean ZBateson\MailMimeParser\Message\PartFilter::failsSignedPartFilter(\ZBateson\MailMimeParser\Message\MimePart $part)

Returns true if the passed MimePart fails the filter's signedpart filter
settings.



* Visibility: **private**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### failsHeaderPartFilter

    boolean ZBateson\MailMimeParser\Message\PartFilter::failsHeaderPartFilter(\ZBateson\MailMimeParser\Message\MimePart $part)

Returns true if the passed MimePart fails the filter's header filter
settings.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**



### filter

    boolean ZBateson\MailMimeParser\Message\PartFilter::filter(\ZBateson\MailMimeParser\Message\MimePart $part)

Determines if the passed MimePart should be filtered out or not.  If the
MimePart passes all filter tests, true is returned.  Otherwise false is
returned.



* Visibility: **public**


#### Arguments
* $part **[ZBateson\MailMimeParser\Message\MimePart](ZBateson-MailMimeParser-Message-MimePart)**


