Starting with v1.5.25.2, you can now implement custom web/file buffers. Useful for any use case a developer may have whether small or big.

The custom buffer has to be able to read the data, seek and retrieve the specific byte range of the data and then return the output. File errors and response codes that are not 200 or 206 should throw an exception. For file buffers, the input will be a resource/file descriptor. For web buffers, the URL of the file will be provided. What you ultimately implement is up to you.

Every custom buffer must have parameters `(string $data, int $buffer_size, int $level)`. For file buffers, return the buffer. For web buffers, you must return an array consisting of the following format.

```php
[0] => $checksum;
[1] => $total_length;
[2] => $buffer;
```

Custom web/file buffers must be inserted into the KEFData object construction function due to the design of KEF.