ZBateson\MailMimeParser\Stream\PartStream
===============

Implementation of a stream wrapper representing content for a specific MIME
part of an email message.

Basically defines character boundaries for a "parent" stream - namely the
main stream for a message - where read operations are not permitted beyond
the character boundaries of a specific part.  The boundaries are parsed from
parameters passed as the "path" to stream_open (with fopen, etc...)

Note that only read operations are permitted.


* Class name: PartStream
* Namespace: ZBateson\MailMimeParser\Stream



Constants
----------


### STREAM_WRAPPER_PROTOCOL

    const STREAM_WRAPPER_PROTOCOL = 'mmp-mime-message'





Properties
----------


### $id

    protected integer $id





* Visibility: **protected**


### $handle

    protected resource $handle





* Visibility: **protected**


### $start

    protected integer $start





* Visibility: **protected**


### $end

    protected integer $end





* Visibility: **protected**


### $registry

    protected \ZBateson\MailMimeParser\Stream\PartStreamRegistry $registry





* Visibility: **protected**


### $position

    private integer $position





* Visibility: **private**


Methods
-------


### __construct

    mixed ZBateson\MailMimeParser\Stream\PartStream::__construct()

Constructs a PartStream.



* Visibility: **public**




### parseOpenPath

    mixed ZBateson\MailMimeParser\Stream\PartStream::parseOpenPath(string $path, string $id, integer $start, integer $end)

Extracts the PartStreamRegistry resource id, start, and end positions for
the passed path and assigns them to the passed-by-reference parameters
$id, $start and $end respectively.



* Visibility: **private**


#### Arguments
* $path **string**
* $id **string**
* $start **integer**
* $end **integer**



### stream_open

    boolean ZBateson\MailMimeParser\Stream\PartStream::stream_open(string $path, string $mode, integer $options, string $opened_path)

Called in response to fopen, file_get_contents, etc.

.. with a
PartStream::STREAM_WRAPPER_PROTOCOL, e.g.,
fopen('mmp-mime-message://...');

The \ZBateson\MailMimeParser\Message object ID must be passed as the
'host' part in $path.  The start and end boundaries of the part must be
passed as query string parameters in the path, for example:

fopen('mmp-mime-message://123456?start=0&end=20');

This would open a file handle to a MIME message with the ID 123456, with
a start offset of 0, and an end offset of 20.

TODO: $mode is not validated, although only read operations are
implemented in PartStream.  $options are not checked for error reporting
mode.

* Visibility: **public**


#### Arguments
* $path **string** - &lt;p&gt;The requested path&lt;/p&gt;
* $mode **string** - &lt;p&gt;The requested open mode&lt;/p&gt;
* $options **integer** - &lt;p&gt;Additional streams API flags&lt;/p&gt;
* $opened_path **string** - &lt;p&gt;The full path of the opened resource&lt;/p&gt;



### stream_close

    mixed ZBateson\MailMimeParser\Stream\PartStream::stream_close()

Decreases the ref count for the underlying resource handle, which allows
the PartStreamRegistry to close it once no more references to it exist.



* Visibility: **public**




### stream_read

    string ZBateson\MailMimeParser\Stream\PartStream::stream_read(integer $count)

Reads up to $count characters from the stream and returns them.



* Visibility: **public**


#### Arguments
* $count **integer**



### stream_tell

    integer ZBateson\MailMimeParser\Stream\PartStream::stream_tell()

Returns the current read position.



* Visibility: **public**




### stream_eof

    boolean ZBateson\MailMimeParser\Stream\PartStream::stream_eof()

Returns true if the end of the stream has been reached.



* Visibility: **public**




### streamSeekSet

    boolean ZBateson\MailMimeParser\Stream\PartStream::streamSeekSet(integer $pos)

Checks if the position is valid and seeks to it by setting
$this->position



* Visibility: **private**


#### Arguments
* $pos **integer**



### stream_seek

    boolean ZBateson\MailMimeParser\Stream\PartStream::stream_seek(integer $offset, integer $whence)

Moves the pointer to the given offset, in accordance to $whence.



* Visibility: **public**


#### Arguments
* $offset **integer**
* $whence **integer** - &lt;p&gt;One of SEEK_SET, SEEK_CUR and SEEK_END.&lt;/p&gt;



### stream_stat

    array ZBateson\MailMimeParser\Stream\PartStream::stream_stat()

Returns information about the opened stream, as would be expected by
fstat.



* Visibility: **public**



