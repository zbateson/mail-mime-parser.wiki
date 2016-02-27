ZBateson\MailMimeParser\UUEncodeStreamFilter
===============

Stream filter converts uuencoded text to its raw binary.




* Class name: UUEncodeStreamFilter
* Namespace: ZBateson\MailMimeParser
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

    array<mixed,string> ZBateson\MailMimeParser\UUEncodeStreamFilter::getLines(object $bucket)

Returns an array of complete lines (including line endings) from the
passed $bucket object.

If the last line on $bucket is incomplete, it's assigned to
$this->leftover and prepended to the first element of the first line in
the next call to getLines.

* Visibility: **private**


#### Arguments
* $bucket **object**



### filter

    integer ZBateson\MailMimeParser\UUEncodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


