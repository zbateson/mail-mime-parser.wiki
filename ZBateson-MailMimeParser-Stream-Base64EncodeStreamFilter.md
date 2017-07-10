ZBateson\MailMimeParser\Stream\Base64EncodeStreamFilter
===============

Unfortunately neither the built-in base64 encoder in PHP, nor the HHVM
implementation for their ConvertFilter seem to handle large streams
correctly.  There appears to be no provision for data coming in when they&#039;re
not split on 3 byte-chunks (each 3-byte chunk trnaslates to 4-bytes of base64
encoded data).




* Class name: Base64EncodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mmp-convert.base64-encode'





Properties
----------


### $numBytesWritten

    private integer $numBytesWritten





* Visibility: **private**


### $leftovers

    private \ZBateson\MailMimeParser\Stream\StreamLeftover $leftovers





* Visibility: **private**


Methods
-------


### convertAndAppend

    mixed ZBateson\MailMimeParser\Stream\Base64EncodeStreamFilter::convertAndAppend(string $data, resource $out)

Base64-encodes the passed $data string and appends it to $out.



* Visibility: **private**


#### Arguments
* $data **string** - &lt;p&gt;data to convert&lt;/p&gt;
* $out **resource** - &lt;p&gt;output bucket stream&lt;/p&gt;



### readAndConvert

    mixed ZBateson\MailMimeParser\Stream\Base64EncodeStreamFilter::readAndConvert(resource $in, resource $out, integer $consumed)

Reads from the input bucket stream, converts, and writes the uuencoded
stream to $out.



* Visibility: **private**


#### Arguments
* $in **resource** - &lt;p&gt;input bucket stream&lt;/p&gt;
* $out **resource** - &lt;p&gt;output bucket stream&lt;/p&gt;
* $consumed **integer** - &lt;p&gt;incremented by number of bytes read from $in&lt;/p&gt;



### filter

    integer ZBateson\MailMimeParser\Stream\Base64EncodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**



### onCreate

    mixed ZBateson\MailMimeParser\Stream\Base64EncodeStreamFilter::onCreate()

Sets up the leftovers object



* Visibility: **public**



