ZBateson\MailMimeParser\Stream\ConvertStreamFilter
===============






* Class name: ConvertStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mmp-convert.*'





Properties
----------


### $leftover

    private string $leftover = ''





* Visibility: **private**


### $fnFilterName

    private string $fnFilterName





* Visibility: **private**


Methods
-------


### onCreate

    boolean ZBateson\MailMimeParser\Stream\ConvertStreamFilter::onCreate()

Sets up which function should be called.



* Visibility: **public**




### getFilteredBucket

    mixed ZBateson\MailMimeParser\Stream\ConvertStreamFilter::getFilteredBucket(string $data)

Sets up a remainder of read bytes if one of the last two bytes
read is an '=' since quoted_printable_decode wouldn't work if one
read operation ends with "=3" and the next begins with "D" for
example.



* Visibility: **private**


#### Arguments
* $data **string**



### filter

    integer ZBateson\MailMimeParser\Stream\ConvertStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts calls the relevant encode/decode filter
and chunk_split if needed, before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**


