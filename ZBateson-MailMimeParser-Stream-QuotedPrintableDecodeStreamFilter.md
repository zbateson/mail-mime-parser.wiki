ZBateson\MailMimeParser\Stream\QuotedPrintableDecodeStreamFilter
===============






* Class name: QuotedPrintableDecodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'convert.quoted-printable-decode'





Properties
----------


### $leftover

    private string $leftover = ''





* Visibility: **private**


Methods
-------


### getLines

    array<mixed,string> ZBateson\MailMimeParser\Stream\QuotedPrintableDecodeStreamFilter::getLines(object $bucket)

Returns an array of complete lines (including line endings) from the
passed $bucket object.

If the last line on $bucket is incomplete, it's assigned to
$this->leftover and prepended to the first element of the first line in
the next call to getLines.

* Visibility: **private**


#### Arguments
* $bucket **object**



### filterBucketLines

    string ZBateson\MailMimeParser\Stream\QuotedPrintableDecodeStreamFilter::filterBucketLines(array $lines, integer $consumed)

Filters the lines in the passed $lines array, returning a concatenated
string of decoded lines.



* Visibility: **private**


#### Arguments
* $lines **array**
* $consumed **integer**



### filter

    integer ZBateson\MailMimeParser\Stream\QuotedPrintableDecodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


