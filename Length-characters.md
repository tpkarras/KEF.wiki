Length characters are characters encoded in UCS-4 that when converted to ISO10646-1 represent the total length of bytes in the string that follows. Length characters are used to indicate the lengths for the following types of strings.

1. GCM/CCM tag when using GCM/CCM mode.
2. Initialization Vector if the cipher supports it.
3. The encrypted data.

Length characters are also used for the following variables in the header.

1. The original byte length of the content before encryption.
2. The byte range.
3. When to switch the passphrase if multiple passphrases were used.

More information on ISO10646-1/UCS-4/Unicode and how it works can be found [here](https://www.cl.cam.ac.uk/~mgk25/ucs/ISO-10646-UTF-8.html).

Depending on the framework/language version, your framework/language may have tools to convert a UCS-4 character to an ISO10646-1 integer and vice versa. If however your framework/language version does not have a tool to convert from/to UCS-4/ISO10646-1, you will have to create your own function using the information provided in the link.