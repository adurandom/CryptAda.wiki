## Contents
* [Overview](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#overview)
* [Generic parameters](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#generic_parameters)
* [Constants](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#constants)
* [Types](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#types)
   * [Digit](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#digit)

* [Subprograms](https://github.com/adurandom/CryptAda/wiki/CryptAda.Big_Naturals#subprograms)

## Overview
Cryptography is mostly a practical application of number theory, this package provides the core implementation of the numeric primitives that will be used by most of the cryptographic algorithms in **CryptAda**. This package provides an implementation of multiprecission natural number arithmetic.

**CryptAda** big natural numbers, as any other number, consist of a sequence of digits. In this case, in order to provide the capabilities required for cryptography aplications, each digit has a size of 32 bit so a single digit could represent values in the range `0 .. (2 ** 32) - 1` or, in decimal from 0 to 4,294,967,295.

CryptAda.Big_Naturals is a generic package that must be instantiated providing a positive generic argument which is the maximum number of digits a Big_Natural number could have. So, for example, if instantiated used the value 256, the Big_Natural type could represent values in the range `0 .. (2 ** 8196) - 1` or 8,196-bit values (which, by the way, could beinsanely big numbers, you could check it out by using [this calculator](https://defuse.ca/big-number-calculator.htm)).

The name Big_Natural was provided by historical reasons and could be misleading because Big_Natural values could act as naturals and as modular values depending on the operations performed.

## Generic parameters
### Max_Digits
```ada
generic
   Max_Digits                    : Positive;
package CryptAda.Big_Naturals is
   ...
end CryptAda.Big_Naturals;
```

Max_Digits is a positive value that specifies the maximum number of digits a Big_Natural value can have.

Next example instantiate Big_Naturals with Max_Digits set to 256 to handle 8,196-bit values.

```ada
with CryptAda.Big_Naturals;

...

declare
   package BN_8196 is new CryptAda.Big_Naturals(Max_Digits => 256);
   use BN_8196;

   Big_One     : Big_Natural;
begin
   ...
end;
```
## Constants
The package declares the next public constants that set the number of bits a `Big_Natural` digit has and the maximum number of bits a `Big_Natural` value has for an specific instantiation:

```ada
Digit_Bits                    : constant Positive := 32;
Max_Bits                      : constant Positive := Digit_Bits * Max_Digits;
```
## Types   
### Digit
The type that represent the digits that conform a `Big_Natural` value.

```ada
subtype Digit is CryptAda.Pragmatics.Four_Bytes;
```
