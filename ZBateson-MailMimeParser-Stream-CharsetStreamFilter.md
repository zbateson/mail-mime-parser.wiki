ZBateson\MailMimeParser\Stream\CharsetStreamFilter
===============

Implements a filter converting the stream&#039;s character encoding while reading
from it, so the charset of strings returned by read operations are guaranteed
to be encoded to UTF-8.

The underlying charset is set on the filtername used when creating the
stream with stream_filter_append - it is assumed the charset is after a '.'
character in the name.


* Class name: CharsetStreamFilter
* Namespace: ZBateson\MailMimeParser\Stream
* Parent class: php_user_filter



Constants
----------


### STREAM_FILTER_NAME

    const STREAM_FILTER_NAME = 'mailmimeparser-encode.*'





Properties
----------


### $charset

    protected string $charset = 'iso-8859-1'





* Visibility: **protected**


Methods
-------


### filter

    integer ZBateson\MailMimeParser\Stream\CharsetStreamFilter::filter(resource $in, resource $out, integer $consumed, boolean $closing)

Filter implementation converts encoding before returning PSFS_PASS_ON.



* Visibility: **public**


#### Arguments
* $in **resource**
* $out **resource**
* $consumed **integer**
* $closing **boolean**



### onCreate

    mixed ZBateson\MailMimeParser\Stream\CharsetStreamFilter::onCreate()

Overridden to extract the charset from the filtername.  An example of a
filter name sent to stream_filter_append with a charset would be:

stream_filter_append(resource, 'mailmimeparser-encode.utf-8');

* Visibility: **public**



