Framer
------

#### Sending PING frame with content that is not 8 byte long ####

#### Sending a frame over the HTTP frame size limit ####

#### Sending connection-level frames with non-0 stream ID ####

#### Sending stream level frame with 0 ID ####

Compression
-----------

#### Sending invalid compression data ####

#### Interleaving a HEADER or PUSH_STREAM frame series with other frames ####

#### Sending a legal representation with huge (> 2^64) numbers ####

Connection Handling
-------------------

#### Initiating a stream with a stream ID that is lower than the last one ####

#### Initiating a stream with a stream ID that belongs to the other end ####

Stream Handling
---------------

#### Sending invalid frames in certain stream states ####

Frames that should trigger RST_STREAM response, by stream state:

* idle: anything other than HEADER and PUSH_PROMISE ([not well defined](https://github.com/http2/http2-spec/issues/165))
* reserved (local): anything other than HEADER and RST_STREAM ([not well defined](https://github.com/http2/http2-spec/issues/165))
* reserved (remote): anything other than HEADER and RST_STREAM
* open: anything other than DATA, WINDOW_UPDATE and RST_STREAM ([not well defined](https://github.com/http2/http2-spec/issues/165))
* half closed (local): anything
* half closed (remote): same as open
