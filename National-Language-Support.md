## Character

When narrow character (IDL/C++ `char` type) value is passed across the
interface boundaries, it always considered as ASCII (0-127) character.
Try to pass narrow character with value \> 127 across the interface
boundary causes CODESET_INCOMPATIBLE exception. Any locale code page may
be used inside the class code. But, when character data is passed across
the interface boundary, it must be ASCII.

## String

IDL `string` type is mapped to std::basic_string\<char\>. When it is
passed across the interface boundaries, it always considered as UTF-8
encoded string. Any locale code page may be used inside the class code.
But, when a string is passed across the interface boundary, it must be
UTF-8 encoded.

All strings passed to and from the system API are also considered as UTF-8 encoded.

## Wide Character

IDL `wchar` type is mapped to C++ `wchar_t` type, which in Nirvana
always has 2-byte size and UCS-2 encoded.

## Wide String

IDL `wstring` type is mapped to std::basic_string\<wchar_t\> and always
UCS-2 encoded.

If 16 bit is not enough for representation of some Unicode characters, a
programmer can use:

- std::basic_string\<char32_t\> for processing.

- UTF-8 encoded std::basic_string\<char\> for passing data across the
  interface boundaries.

## Multi-byte Code Pages

Any multi-byte character sets, except for UTF-8, are not supported.
