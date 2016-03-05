ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter
===============






* Class name: Base64DecodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'convert.base64-decode'





Properties
----------


### $leftover

    private string $leftover = ''





* Visibility: **private**


Methods
-------


### getRawBytes

    array<mixed,string> ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter::getRawBytes(object $bucket)

Returns an array of complete lines (including line endings) from the
passed $bucket object.

If the last line on $bucket is incomplete, it's assigned to
$this->leftover and prepended to the first element of the first line in
the next call to getLines.

* Visibility: **private**


#### Arguments
* $bucket **object**



### filterLine

    string ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter::filterLine(string $line)

Filters a single line of encoded input.  Returns NULL if the end has been
reached.



* Visibility: **private**


#### Arguments
* $line **string**



### filterBucketBytes

    string ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter::filterBucketBytes(array $lines, integer $consumed)

Filters the lines in the passed $lines array, returning a concatenated
string of decoded lines.



* Visibility: **private**


#### Arguments
* $lines **array**
* $consumed **integer**



### filter

    integer ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


