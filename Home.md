
## Design Considerations

* Files may be very large

    * Reading entire file into memory may not be possible 
    * Use an InputStream instead of reading request body content into a String

* Request volume may be very high

    * Multiple concurrent requests may consume too much resources
    * Limit work done during a request

* Reading values from large flight logs may be slow

    * Read using a Stream
    * Parse files asynchronously, outside of HTTP request/response cycle
    * Store parsed values in persistent storage, for later fast retrieval 

