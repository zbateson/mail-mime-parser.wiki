ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter
===============

Unfortunately neither the built-in base64 decoder in PHP, nor the HHVM
implementation for their ConvertFilter seem to handle large streams
correctly.  There appears to be no provision for data coming in when they&#039;re
not split on 4 byte-chunks (each 4-byte chunk of base-64 encoded data
translates to 3-bytes of unencoded data).

encoded data).


* Class name: Base64DecodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mmp-convert.base64-decode'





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



### filter

    integer ZBateson\MailMimeParser\Stream\Base64DecodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


