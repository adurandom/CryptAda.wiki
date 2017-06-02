## Contents
* [Overview](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists.Identifier_Item#overview)
* [Subprograms](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#subprograms)
  * [Copy_Identifier](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists.Identifier_Item#copy_identifier)
  * [Text_2_Identifier](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists.Identifier_Item#text_2_identifier)
  * [Identifier_2_Text](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists.Identifier_Item#identifier_2_text)

## Overview
This package provides functionality for handling Identifiers either as items in lists or as item name in both, text form and as Identifier objects. Manipulation of Identifiers in the enumeration form is provided by the generic package CryptAda.Lists.Enumeration_Item.

Identifiers are character sequence that meet the syntax rules for Ada identifiers:

* First character must be a letter (Ada.Characters.Handling.Is_Letter shall return True for that character).
* Next characters must be either alphanumeric characters or the underscore '_' character.
* No two or more consecutive underscore characters are allowed and the underscore could not be the last character of the identifier.
* Ada reserved words are not allowed as identifiers.

Identifier comparison is case unsensitive, when converting from identifier text to Identifier, any whitespace (' ' | HT .. CR) before first identifier character or after the last identifier character is removed.

Case, when returning back the text from an Identifier object is preserved.

Maximum length for identifier is defined by the constant Identifier_Max_Length defined in CryptAda.Lists.

A null identifier represents an undefined identifier and is the value that an Identifier object acquires when its definition is elaborated.

## Subprograms
### Copy_Identifier
#### Specification
```ada
   procedure   Copy_Identifier(
                  From           : in     Identifier;
                  To             : in out Identifier);
```
#### Purpose
Returns in `To` a copy of `From`.

#### Arguments
* **From**. Source Identifier of the copy.
* **To**. Target Identifier of the copy.
#### Exceptions
* **CryptAda_Identifier_Error** if `From` is a null identifier.
* **CryptAda_Storage_Error** if an error is raised when allocating space for the copied items.

### Text_2_Identifier
#### Specification
```ada
   procedure   Text_2_Identifier(
                  From           : in     Identifier_Text;
                  To             : in out Identifier);
```
#### Purpose
Converts an identifier text to its identifier representation.

#### Arguments
* **From**. Identifier text to convert.
* **To**. Identifier resulting from `From` conversion.
#### Exceptions
* **CryptAda_Overflow_Error** if `From` identifier characters exceeds the maximum defined length for identifiers.
* **CryptAda_Storage_Error** if an error is raised when allocating space for the identifier.
* **CryptAda_Syntax_Error** if `From` does not meet the syntax rules for identifiers.

### Identifier_2_Text
#### Specification
```ada
   procedure   Identifier_2_Text(
                  From           : in     Identifier;
                  To             :    out Identifier_Text;
                  Length         :    out Positive);

   function    Identifier_2_Text(
                  From           : in     Identifier)
      return   Identifier_Text;
```
#### Purpose
Returns the text representation of an identifier value.

Two overloaded forms are provided: a procedure form and a function form.

The case of the identifier characters in the identifier text returned by these subprograms is preserved so:

```ada
declare
   Id_Text_1     : constant Identifier_Text := "Hello";
   Id            : Identifier;
begin
   Text_2_Identifier(Id_Text_1, Id);

   declare
      Id_Text_2 : constant Identifier_Text := Identifier_2_Text(Id);
      B         : Boolean := (Id_Text_1 = Id_Text_2);
   begin
      -- B is always True.
   end;
end;
```

#### Arguments
* **From**. Identifier from which the text form is to be returned.
* **To**. Procedure form, `Identifier_Text` object where the text form of `From` will be copied.
* **Length**. Procedure form, number of characters copied to `To`.

### Returned value
Function form, `Identifier_Text` value containing the text representation of `From`.

#### Exceptions
* **CryptAda_Identifier_Error** if `From` is a null identifier.
* **CryptAda_Overflow_Error** (procedure form) if `To` length is not enough to hold the text representation of `From`.

### Is_Null
#### Specification
```ada
   function    Is_Null(
                  What           : in     Identifier)
      return   Boolean;
```
#### Purpose
Checks whether or not an Identifier is null.

#### Arguments
* **What**. Identifier to check.

### Returned value
Boolean value indicating whether the Identifier is null or not.

#### Exceptions
None.

### Make_Null
#### Specification
```ada
   procedure   Make_Null(
                  What           : in out Identifier);
```
#### Purpose
Makes a given identifier null.

#### Arguments
* **What**. Identifier to make null.

#### Exceptions
None.

### Is_Equal
#### Specification
```ada
   function    Is_Equal(
                  Left           : in     Identifier;
                  Right          : in     Identifier)
      return   Boolean;
```
#### Purpose
Equality test for Identifiers. Two identifiers are equal if:
* They are both null.
* They contain the same sequence of characters ignoring case for letters.

Note:
```ada
declare
   Id_T_1        : constant Identifier_Text := "Hello";
   Id_T_2        : constant Identifier_Text := "HELLO";
   Id_1          : Identifier;
   Id_2          : Identifier;
begin
   Text_2_Identifier(Id_T_1, Id_1);
   Text_2_Identifier(Id_T_2, Id_2);

   -- (Id_T_1 = Id_T_2) is always False.
   -- Is_Equal(Id_1, Id_2) is always True.
end;
```
#### Arguments
* **Left**. First identifier to compare.
* **Right**. Second identifier to compare.

#### Returned value
Boolean value indicating if the identifiers are equal or not.

#### Exceptions
None.



   --[Is_Equal]-----------------------------------------------------------------
   -- Purpose:
   -- Equality test for Identifiers.
   -----------------------------------------------------------------------------
   -- Arguments:
   -- Left                 First Identifier to test.
   -- Right                Second Identifier to test.
   -----------------------------------------------------------------------------
   -- Returned value:
   -- Boolean value that indicates the result of equality test. True if Left
   -- and Right are equal, False otherwise.
   -----------------------------------------------------------------------------
   -- Exceptions:
   -- None.
   -----------------------------------------------------------------------------

   function    Is_Equal(
                  Left           : in     Identifier;
                  Right          : in     Identifier)
      return   Boolean;

   --[Text_Length]--------------------------------------------------------------
   -- Purpose:
   -- Returns the text length of an identifier.
   -----------------------------------------------------------------------------
   -- Arguments:
   -- Of_Id                Identifier to get its test length.
   -----------------------------------------------------------------------------
   -- Returned value:
   -- Natural value with identifier text length (0 means Of_Id is null).
   -----------------------------------------------------------------------------
   -- Exceptions:
   -- None.
   -----------------------------------------------------------------------------

   function    Text_Length(
                  Of_Id          : in     Identifier)
      return   Natural;


