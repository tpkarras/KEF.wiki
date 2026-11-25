Encrypting data is a one step process and decrypting data is a two step process. All you need for encrypting and decrypting is the key and/or AAD provided when encrypting and a KEFInfo instance which contains essential information needed to decrypt the data.

## Encrypting data

Encrypting data is done through the **encryptData()** function which will take the data provided and split it into ranges set by the byte range of which can be the default or manually set.

> [!IMPORTANT]
> The byte range cannot be less than the **MIN_BYTES** or **MAX_BYTES** constants. Anything below or above will either cause a segmentation fault or be too much for OpenSSL to handle.

The description for the **encryptData()** function is below.

```php
tpkarras\KEF\encryptData(string $data, array $passphrase, string $cipher, int $byte_range = 0, int $multi_encrypt_split = 0, string|null $aad = null, string|null $output = null)
```

> [!NOTE]
> **$data** can be either a file path or the data itself. **$passphrase** must be an array containing 1 or more strings. **$output** must be a path with a file name at the end, file must not exist prior; if **$output** is not set, function should be assigned to variable.

## Decrypting data

Decrypting data requires one more step than encrypting data.

You will have to create a **KEFData** object in order to decrypt the data.

### KEFData

The **KEFData** object contains the encrypted data and following parameters required for data decryption and subsequent serving of data.

1. The MIME content type, this can be passed as an HTTP Content-Type header.
The Content-Type can be retrieved using this function.
```php
$variable->getContentType()
```
2. The length of the KEF data and the original data, both are used to verify the integrity of both the KEF and original data, it can also be passed as an HTTP Content-Length header.
The Length of either the original or KEF data can be retrieved using this function.
```php
$variable->getLength(bool $type = false)
```
3. The MD5 checksum of the KEF data and the original data, both are used to verify the integrity of both the KEF and original data, it can also be passed as an HTTP Etag header.
The checksum of either the original or KEF data can be retrieved using this function.
```php
$variable->getChecksum(bool $type = false)
```
4. Depending on your use situation, you might want to change the buffer size. You can set the amount (in bytes) using this function.
```php
$variable->setBufferSize(int $buffer_size)
```

To create the KEFData object, simply create a varaible with the file path/URL/data passed into the function like so. You can optionally set the buffer size if you so wish, as well as implement custom web/file buffers.

```php
$variable = new tpkarras\KEF\KEFData(string $data, int $buffer_size = 0, callable|null $file_buffer = null, callable|null $web_buffer = null)
```

> [!NOTE]
> **$data** can be either a file path, a URL or the data itself. **$buffer_size** can be used to specify a custom buffer size in bytes, **$buffer_size** cannot be less than **DEFAULT_BUFFER_SIZE**.

> [!IMPORTANT]
> **$web_buffer** and **$file_buffer** functions must be able to accept parameters ```(string $data, int $buffer_size, int $level)```. Web buffer must return an array with the checksum, total content length and buffer data in that following order. File buffer must return the buffer data.

### Final steps

To finally decrypt the data, pass in the passphrases used. If AAD was used, it must also be provided as well.

```php
$variable->decrypt(array $passphrase, string|null $aad = null, int $start = 0, int $end = -1)
```

> [!NOTE]
> **$passphrase** must be an array of strings. **$start** and **$end** control the range of data retrieved in bytes. **$end** can also be set to -1 which will retrieve the remainder of data.

The decrypted data will be returned in either it's entirety or the range specified. Depending if any exceptions are thrown during the encryption/decryption process.

It is up to you on how to present the data. That should cover the basics of how to encrypt & decrypt.