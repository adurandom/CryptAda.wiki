## Overview
### Lists
Linear lists are used in **CryptAda** mainly to standardize the parameter passing to algorithms and factories. A linear list is a linearly ordered set of data elements called list items. Each list item has an item value. A list item may also have an item name, in which case it is called a named item; if a list item has no item name, it is called an unnamed item.

There are three kinds of linear lists: empty lists, named lists, and unnamed lists. An empty list is a linear list that contains no items. Such a list is not considered to be either named or unnamed. A named list is a non-empty linear list that contains only named items; the names of distinct items in a named list must be distinct. An unnamed list is a non-empty linear list that contains only unnamed items. The values of type `List_Kind` enumerate these three kinds of lists.

### List Items
There are five basic kinds of list items, discriminated on the kind of values they can have: strings, integers, floating point numbers, identifiers and linear lists. The values of type `Item_Kind` enumerate these five kinds of list items. The actual, internal types of list item values are not specified. The means to manipulate these internal values are provided by explicit, external types (or generic type parameters) used by the subprograms in this package and their children packages.

### Identifier values
Identifier values of list items occur in three different forms which are represented by three different external types at the subprograms: an identifier form represented by the limited private type `Identifier`, an identifier text form represented by the type `Identifier_Text` (a subtype of `String` restricted to the syntax of Ada identifiers) and an enumeration form represented by an Ada enumeration type.

The interfaces for manipulating identifier items using the identifier form and the identifier text form are defined in package `CryptAda.Lists.Identifier_Item`. The interfaces for manipulating the identifier item values in an enumeration form are defined by the generic package `CryptAda.Lists.Enumeration_Item` which must be instantiated with the enumeration type.

### Outermost and Current Lists
Lists are represented by the limited private type `List`. Every List object includes a single, outermost linear list which may contain a nested list structure (list with list items containing list items, etc) and, in order to work with such a nested structure, each list object provides a 'current list' which may or may not be the same list as the outermost list. Most operations on lists are on the 'current list'.

### Summary of operations on Lists
The initial value of list objects is the empty list. When a list is empty, its outermost and current list are both empty.

The package `CryptAda.Lists` provides interfaces for:

* extracting values of items in a linear list,
* extracting contiguous sequences of items from a linear list,
* replacing or changing values of items in a linear list, and
* inserting new items into a linear list.

They also include operations which change the designation of the current linear list of a List value, such as:

* making a nested sublist of the current linear list the (new) current linear list, and
* making the linear list containing the current linear list the (new) current linear list.

These two kinds of operations (linear list manipulations and current linear list designations) are independent in the following sense: linear list manipulations do not change the designation of the current linear list of a List value and current linear list designations applied to a List value do not change the nested list structure being represented.

### Text representation of lists
For convenience, a String representation (restricted to strings with the syntax given below) is defined for linear lists.

```
list ::=              empty_list | unnamed_list | named_list
empty_list ::=        ()
unnamed_list ::=      (item_value {,item_value})
named_list ::=        (named_item {, named_item})
named_item ::=        item_name => item_value
item_value ::=        list | quoted_string | identifier | integer_literal | float_literal
```
**Notes:**
1. Whitespace (' ' + HT .. CR) is allowed between any two given tokens, before the beginning of list token, and after the end of list token.
1. Identifiers (either as names or values) must conform the Ada syntax rules for identifiers and must not be Ada reserved words.
1. Identifier comparison is case unsensitive but identifiers, both as names or values preserve the case.
1. Not two items with the same name are allowed in a named list.
1. String values are quoted a quote character inside a string value must be escaped in the usual Ada way (by putting another '"' together).
1. Numeric values must meet the Ada numeric value syntax. Numeric values are obtained by using the Get procedures of Ada.Text_IO.Float_IO and Ada.Text_IO.Integer_IO. If Data_Error is raised this procedure will propagate it as a CryptAda_Syntax_Error.

**Examples:**
```ada
declare
   LT1      : constant String := " (    ) "; -- Empty list
   LT2      : constant String := "(Antonio, Duran)"; -- Unnamed list (two identifier items).   
   LT3      : constant String := "(""Antonio"", ""Duran"")"; -- Unnamed list (two string items note double double quotes).   
   LT4      : constant String := "(Name => ""Antonio"", Age => 53, Height => 1.79, Languages => (Spanish, English))";
   -- LT4 is a text representation of a named list containing a String item (Name), an integer item (Age), a float
   -- item (Height) and a list item (Languages) which is an unnamed list with two items which are Identifiers.
begin
   null;
end;
```
## Constants
The package declares the next public constants that set the maximum number of items a linear list could contain and the maximum allowed identifier length. These values are arbitrary and could be changed if need arose:

```ada
   List_Length                   : constant Positive := 4096;
   Identifier_Max_Length         : constant Positive := 256;
```

## Types
### List
This is the type that represent the lists. Is a limited private type so no equality tests are implicitly provided. The package contains subprograms to test List equality which is defined according the following rule:

Two linear lists are equal if and only if:
1. both lists are of the same kind (i.e., named, unnamed or empty), and
1. both lists contain the same number of list items, and
1. in the case of named lists, for each position in the list, the names of the list items at this position are equal under identifier-equality, and
1. for each position in the list, the values of the list items at this position are of the same kind and are equal according to the appropriate form of equality (as described above), i.e.:
   * for identifier items, identifier equality of the identifier text forms and, in the case of two enumerated identifier items, equality of enumeration positions as well;
   * for string items, string equality;
   * for integer items, integer equality;
   * for floating point items, floating point equality;
   * for list items (whose values are in turn lists), list equality as defined in this rule.

Equality of lists involving floating point items should be applied with considerable caution and awareness of all the issues documented in [1815A], Section 4.5.7, regarding the accuracy of relational operations with real operands.

```ada
   type List is tagged limited private;
```
List_Text

   --[List_Text]----------------------------------------------------------------
   -- Type for list text representations.
   -----------------------------------------------------------------------------

   subtype List_Text is String;

   --[List_Size]----------------------------------------------------------------
   -- Type for size (number of items) in a list
   -----------------------------------------------------------------------------

   type List_Size is new Natural range 0 .. List_Length;

   --[Position_Count]-----------------------------------------------------------
   -- Type for positions of items in Lists.
   -----------------------------------------------------------------------------

   subtype Position_Count is List_Size range 1 .. List_Size'Last;

   --[Insert_Count]-------------------------------------------------------------
   -- Type for insertion points of items in lists.
   -----------------------------------------------------------------------------

   subtype Insert_Count is List_Size range 0 .. List_Size'Last - 1;

   --[List_Kind]----------------------------------------------------------------
   -- Type that identifies the list kind.
   --
   -- Empty          Empty lists are lists without any items.
   -- Unnamed        Unnamed lists are lists in which elements are accessed by
   --                position.
   -- Named          Named lists are lists in which any element is identified
   --                by a identifier.
   -----------------------------------------------------------------------------

   type List_Kind is
      (
         Empty,
         Unnamed,
         Named
      );

   --[Item_Kind]----------------------------------------------------------------
   -- Type that identifies the different kind of items a list can hold.
   -----------------------------------------------------------------------------

   type Item_Kind is
      (
         List_Item_Kind,
         String_Item_Kind,
         Float_Item_Kind,
         Integer_Item_Kind,
         Identifier_Item_Kind
      );

   --[Identifier]---------------------------------------------------------------
   -- Identifier describes the values used to designate list identifiers. List
   -- identifiers name the values in named lists and could be also values
   -- by themselves (Identifier_Item_Kind).
   --
   -- Values of this type are used in different list subprograms to access
   -- elements in named lists or as values of enumerated types as elements of
   -- the lists.
   --
   -- Identifiers must conform the syntax for Ada identifiers and must not be
   -- Ada reserved words.
   -----------------------------------------------------------------------------

   type Identifier is tagged limited private;

   --[Identifier_Text]----------------------------------------------------------
   -- Type for handling text (external) representation of identifiers. List
   -- identifiers must conform the Ada Syntax for Indentifiers.
   -----------------------------------------------------------------------------

   subtype Identifier_Text is String;
