**CryptAda** is a library of cryptographic primitives written entirely in Ada. It is based on an old development, called [**AdaCF**](https://sourceforge.net/projects/adacf/) or **Ada Cryptographic Framework** coded in the early 2000. 

**CryptAda** is a continuous and evolving effort so changes are expected with a frequency that depends heavily on my free time.

Beyond some support packages, CryptAda provides (as of this writing) the following functionality:

* Text encoders to encode binary values into text:
   * Hexadecimal text encoder
   * Base16 text encoder
   * Base64 text encoder
   * MIME texte encoder

* Cryptographic Hash (message digests)

   * MD2
   * MD4
   * MD5
   * RIPEMD (128, 160, 256, and 320 bit hashes)
   * SHA-1
   * SHA-2 (224, 256, 384, and 512 bit hashes)
   * SHA-3 (224, 256, 384, and 512 bit hashes)
   * Snefru (128 and 256 bits with 4 and 8 Security Levels)
   * Tiger (128, 160, and 192 bit hashes with 3 and 4 passes)
   * HAVAL (128, 160, 192, 224, and 256 bit hashes with 3, 4, or 5 passes)
   * Whirlpool
   * BLAKE-1 (224, 256, 384, and 512 bit hashes)
   * BLAKE2s 
   * BLAKE2b

* Secure Pseudorandom Byte Generators

   * RSA Reference based implementation.
   * An experimental CryptAda PRNG based on two hash algorithms
 
* Symmetric Block Ciphers:
   * DES
   * DESX
   * DES2X
   * Triple DES-EDE (TDEA)
   * CAST-128
   * AES 
   * Blowfish
   * RC2
   * IDEA
   * Twofish

* Symmetric Stream Ciphers:
   * RC4
