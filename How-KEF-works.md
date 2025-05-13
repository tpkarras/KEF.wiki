**KEF** is an encryption format designed to store rows of strings of encrypted data alongside additional information required depending on cipher. Each string follows the format provided below.

**LENGTH**(*character*):**CONTENT**(*binary*)

The encrypted data is preceded by octets presented in the following format.

**LENGTH**(*series of octets representing number of octets*):**CONTENT**(*series of octets*)