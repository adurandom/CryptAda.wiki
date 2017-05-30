# So what is implemented in **CryptAda**?
At this time, and beyond some support functionality, **CryptAda** provides:

* **Text encoders** that allow to encode binary information into text and to decode the text into the corresponding binary data. The text encoders currently implemented in CryptAda are:
   * Hexadecimal text encoder. Encodes binary data into sequences of hexadecimal digits.
   * Base16 text encoder. Implemented according the [RFC 4648](https://tools.ietf.org/html/rfc4648)
   * Base64 text encoder. Implemented according the [RFC 4648](https://tools.ietf.org/html/rfc4648)
   * MIME encoder. Implemented according the [RFC 2045](https://tools.ietf.org/html/rfc2045)