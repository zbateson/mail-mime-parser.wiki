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


### $fnFilterName

    private string $fnFilterName





* Visibility: **private**


Methods
-------


### onCreate

    boolean ZBateson\MailMimeParser\Stream\ConvertStreamFilter::onCreate()

Sets up which function should be called.



* Visibility: **public**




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


