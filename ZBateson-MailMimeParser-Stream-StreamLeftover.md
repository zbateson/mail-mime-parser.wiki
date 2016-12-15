ZBateson\MailMimeParser\Stream\StreamLeftover
===============

Unfortunately using a class object specifically to handle leftovers seems to
be the only way.  The last call to php_user_filter with $closing set to true
doesn&#039;t seem to be &#039;writable&#039; to $out, if the entire stream is in a single
buffer.  If, however, the stream is large enough to be buffered multiple
times, the before last call seems to both contain data and have $closing set
to true.




* Class name: StreamLeftover
* Namespace: ZBateson\MailMimeParser\Stream





Properties
----------


### $value

    public mixed $value = ''





* Visibility: **public**


### $encodedValue

    public mixed $encodedValue = ''





* Visibility: **public**



