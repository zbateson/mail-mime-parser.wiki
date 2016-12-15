ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter
===============

Stream filter converts uuencoded text to its raw binary.




* Class name: UUDecodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mailmimeparser-uudecode'





Properties
----------


### $leftover

    private string $leftover = ''





* Visibility: **private**


Methods
-------


### getLines

    array<mixed,string> ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::getLines(object $bucket)

Returns an array of complete lines (including line endings) from the
passed $bucket object.

If the last line on $bucket is incomplete, it's assigned to
$this->leftover and prepended to the first element of the first line in
the next call to getLines.

* Visibility: **private**


#### Arguments
* $bucket **object**



### isEmptyOrStartLine

    boolean ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::isEmptyOrStartLine(string $line)

Returns true if the passed $line is empty or matches the beginning header
pattern for a uuencoded message.



* Visibility: **private**


#### Arguments
* $line **string**



### isEndLine

    boolean ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::isEndLine(string $line)

Returns true if the passed $line is either a backtick character '`' or
the string 'end' signifying the end of the uuencoded message.



* Visibility: **private**


#### Arguments
* $line **string**



### filterLine

    string ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::filterLine(string $line)

Filters a single line of encoded input.  Returns NULL if the end has been
reached.



* Visibility: **private**


#### Arguments
* $line **string**



### filterBucketLines

    string ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::filterBucketLines(array $lines, integer $consumed)

Filters the lines in the passed $lines array, returning a concatenated
string of decoded lines.



* Visibility: **private**


#### Arguments
* $lines **array**
* $consumed **integer**



### filter

    integer ZBateson\MailMimeParser\Stream\UUDecodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


