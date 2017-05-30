# So what is implemented in **CryptAda**?
At this time, and beyond some support functionality, **CryptAda** provides:

* **Text encoders** that allow to encode binary information into text and to decode the text into the corresponding binary data. The text encoders currently implemented in **CryptAda** are:

   * Hexadecimal text encoder. Encodes binary data into sequences of hexadecimal digits.
   * Base16 text encoder. Implemented according the [RFC 4648](https://tools.ietf.org/html/rfc4648)
   * Base64 text encoder. Implemented according the [RFC 4648](https://tools.ietf.org/html/rfc4648)
   * MIME encoder. Implemented according the [RFC 2045](https://tools.ietf.org/html/rfc2045)

* [**Cryptographic hash functions**](https://en.wikipedia.org/wiki/Cryptographic_hash_function) that map data of arbitrary length into fixed length hashes. These functions are also known as message digests.
   * MD2 ([Wikipedia](https://en.wikipedia.org/wiki/MD2_(cryptography))). Implemented according [RFC 1319](https://tools.ietf.org/html/rfc1319)
   * MD4 ([Wikipedia](https://en.wikipedia.org/wiki/MD4)). Implemented according [RFC 1320](https://tools.ietf.org/html/rfc1320)
   * MD5 ([Wikipedia](https://en.wikipedia.org/wiki/MD5)). Implemented according [RFC 1321](https://tools.ietf.org/html/rfc1321)
   * SHA-1 ([Wikipedia](https://en.wikipedia.org/wiki/SHA-1))
   * SHA-2 (224, 256, 384, and 512-bit hashes) ([Wikipedia](https://en.wikipedia.org/wiki/SHA-2))
   * SHA-3 (224, 256, 384, and 512-bit hashes) ([Wikipedia](https://en.wikipedia.org/wiki/SHA-3))
   * RIPEMD (128, 160, 256, and 320-bit hashes) ([Wikipedia](https://en.wikipedia.org/wiki/RIPEMD))
   * Snefru (128, and 256-bit hashes with security level 4 or 8) ([Wikipedia](https://en.wikipedia.org/wiki/Snefru))
   * Tiger (128, 160, and 192-bit hashes with 3 or 4 passes) ([Wikipedia](https://en.wikipedia.org/wiki/Tiger_(cryptography)))
   * HAVAL (128, 160, 192, 224, and 256-bit hashes with 3 .. 5 passes) ([Wikipedia](https://en.wikipedia.org/wiki/HAVAL))
   * Whirlpool (512-bit hashes) ([Wikipedia](https://en.wikipedia.org/wiki/Whirlpool_(cryptography)))
   * BLAKE-1 (224, 256, 384, and 512-bit hashes) ([Wikipedia](https://en.wikipedia.org/wiki/BLAKE_(hash_function)))
   * BLAKE-2s ([Wikipedia](https://en.wikipedia.org/wiki/BLAKE_(hash_function)))
   * BLAKE-2b ([Wikipedia](https://en.wikipedia.org/wiki/BLAKE_(hash_function)))

* [**Cryptographical secure random generators**](https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator) that generate sequences of pseudorandom bytes.
  * RSA Reference implementation.
  * An experimental CryptAda RNG based on two hash algorithms.

* [**Block ciphers**](https://en.wikipedia.org/wiki/Block_cipher)
   * DES ([Wikipedia](https://en.wikipedia.org/wiki/Data_Encryption_Standard))
   * DESX ([Wikipedia](https://en.wikipedia.org/wiki/DES-X))
   * DES2X
   * TDEA (Triple DES EDE) ([Wikipedia](https://en.wikipedia.org/wiki/Triple_DES))
   * CAST-128 ([Wikipedia](https://en.wikipedia.org/wiki/CAST-128))
   * AES ([Wikipedia](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard))
   * Blowfish ([Wikipedia](https://en.wikipedia.org/wiki/Blowfish_(cipher)))
   * RC2 ([Wikipedia](https://en.wikipedia.org/wiki/RC2))
   * IDEA ([Wikipedia](https://en.wikipedia.org/wiki/International_Data_Encryption_Algorithm))
   * Twofish ([Wikipedia](https://en.wikipedia.org/wiki/Twofish))

* [**Stream ciphers**](https://en.wikipedia.org/wiki/Stream_cipher)
   * RC4 ([Wikipedia](https://en.wikipedia.org/wiki/RC4))
