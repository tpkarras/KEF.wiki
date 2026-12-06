**KEF** is an encryption format designed to store rows of strings of encrypted data alongside additional information required depending on cipher. Each string follows the format provided below.

> **LENGTH**(*character*):**CONTENT**(*binary*)

The **LENGTH** character contains the number of bytes in the following **CONTENT**.

The encrypted data is preceded by octets presented in the following format.

> **LENGTH**(*series of octets representing number of octets*):**CONTENT**(*series of octets*)

The octets are a series of numbers ranging from 0 to 128 or 255. 255 represents a continuation octet, anything that's less than or equal to 128 represents the terminating octet.

The octets represent the following format of information.

> 1. The cipher method that the data was encrypted in.
> 2. The original length of the data before encryption.
> 3. The byte range used to indicate the length of the rows encrypted data.
> 4. The multi-encrypt range if two or more passphrases were used.
> 5. The MIME content type of the original data.
> 6. The MD5 checksum of the original data.
> 7. An array of numbers representing the number of bytes for each **LENGTH** character.

Data cannot be deemed **KEF** if it does not have the preceding octets or length characters.

> [!IMPORTANT]
> The portion of the header before the map of **LENGTH** characters must be extracted and used as AAD. Before reading the array of numbers, make sure to capture the current position at that time.
> You must also append the current range (starting from 0) to the end of the AAD and your implementation must be able to seek and retrieve the proper range in order to decrypt said range.

> [!CAUTION]
> Data in the preceding octets or the following data should not be modified as they contain important information used in the decrypting and verification of encrypted data. Decryption WILL fail if the following conditions are met.
> 1. Octet is not 0-128 or 255.
> 2. Any OpenSSL function returns false. This will be either because of incorrect binary information provided or if the cipher method is not the same used when encrypting data.
> 3. If the length and MD5 hash of both the encrypted and decrypted data do not match. This is non applicable for decrypted data if the range is provided.

Currently only OpenSSL is supported due to **KEF**'s design.

> [!TIP]
> When implementing **KEF**, keys should be stored in a database accessible only to the application. Keys should also be a random binary string of either the recommended length for the cipher method or a length that is greater than or equal to 16.
> It is ultimately up to you as to how you can implement **KEF**.

Implementations of **KEF** may use a buffer to keep memory sizes manageable. This implementation for example has a buffer implemented that reads either a user-defined or a default number of bytes from a file or a URL.

Buffer implementations vary based on how it's implemented by the developer.