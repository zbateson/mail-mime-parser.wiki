ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter
===============

Stream filter converts binary streams to uuencoded text.




* Class name: UUEncodeStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mailmimeparser-uuencode'





Properties
----------


### $leftovers

    private \ZBateson\MailMimeParser\Stream\StreamLeftover $leftovers





* Visibility: **private**


### $headerWritten

    private boolean $headerWritten = false





* Visibility: **private**


Methods
-------


### convertAndAppend

    mixed ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::convertAndAppend(string $data, resource $out)

UUEncodes the passed $data string and appends it to $out.



* Visibility: **private**


#### Arguments
* $data **string** - &lt;p&gt;data to convert&lt;/p&gt;
* $out **resource** - &lt;p&gt;output bucket stream&lt;/p&gt;



### writeUUEncodingHeader

    mixed ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::writeUUEncodingHeader(resource $out)

Writes out the header for a uuencoded part to the passed stream resource
handle.



* Visibility: **private**


#### Arguments
* $out **resource**



### getUUEncodingFooter

    string ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::getUUEncodingFooter()

Returns the footer for a uuencoded part.



* Visibility: **private**




### readAndConvert

    mixed ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::readAndConvert(resource $in, resource $out, integer $consumed)

Reads from the input bucket stream, converts, and writes the uuencoded
stream to $out.



* Visibility: **private**


#### Arguments
* $in **resource** - &lt;p&gt;input bucket stream&lt;/p&gt;
* $out **resource** - &lt;p&gt;output bucket stream&lt;/p&gt;
* $consumed **integer** - &lt;p&gt;incremented by number of bytes read from $in&lt;/p&gt;



### filter

    integer ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**



### onCreate

    mixed ZBateson\MailMimeParser\Stream\UUEncodeStreamFilter::onCreate()

Sets up the leftovers object



* Visibility: **public**



