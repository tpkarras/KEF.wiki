**KEF** is an encryption format designed to store rows of strings of encrypted data alongside additional information required depending on cipher. Each string follows the format provided below.

> **LENGTH**(*character*):**CONTENT**(*binary*)

The **LENGTH** character contains the number of bytes in the following **CONTENT**.

The encrypted data is preceded by octets presented in the following format.

> **LENGTH**(*series of octets representing number of octets*):**CONTENT**(*series of octets*)

As before, **LENGTH** represents the number of octets in the following **CONTENT**.

The octets are a series of numbers ranging from 0 to 128 or 255. 255 represents a continuation octet, anything that's less than or equal to 128 represents the terminating octet.

The octets represent the following format of information.

> 1. The cipher method that the data was encrypted in.
> 2. The original length of the data before encryption.
> 3. The byte range used to indicate the length of the rows encrypted data.
> 4. The MIME content type of the original data.
> 5. The MD5 checksum of the original data.
> 6. An array of numbers representing the number of bytes for each **LENGTH** character.