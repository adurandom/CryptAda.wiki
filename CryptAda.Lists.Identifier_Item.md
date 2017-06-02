## Contents
* [Overview](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists.Identifier_Item#overview)
* [Subprograms](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#subprograms)
  * [Copy_List](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#copy_list)
  * [Make_Empty](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#make_empty)
  * [List_Text](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#list_text)
  * [Text_2_List](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#text_2_list)
  * [List_2_Text](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#list_2_text)
  * [Is_Equal](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#is_equal)
  * [Delete](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#delete)
  * [Get_List_Kind](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#get_list_kind)
  * [Get_Item_Kind](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#get_item_kind)
  * [Splice](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#splice)
  * [Concatenate](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#concatenate)
  * [Extract_List](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#extract_list)
  * [Number_Of_Items](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#number_of_items)
  * [Position_Of_Current_List](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#position_of_current_list)
  * [Current_List_Is_Outermost](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#current_list_is_outermost)
  * [Make_Containing_List_Current](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#make_containing_list_current)
  * [Get_Item_Name](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#get_item_name)
  * [Get_Item_Position](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#get_item_position)
  * [Contains_Item](https://github.com/adurandom/CryptAda/wiki/CryptAda.Lists#contains_item)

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
### Copy_List
#### Specification
```ada
   procedure   Copy_List(
                  From           : in     List'Class;
                  To             : in out List'Class);
```
#### Purpose
Copies the items in From's current list to To. After copy, the current list in To is set to the outermost list. Subsequent modifications on either list will not affect the other list.

#### Arguments
* **From**. Source list of the copy.
* **To**. Target list of the copy.
#### Exceptions
* **CryptAda_Storage_Error** if an error is raised when allocating space for the copied items.

### Make_Empty
#### Specification
```ada
   procedure   Make_Empty(
                  The_List       : in out List'Class);
```
#### Purpose
This procedure makes the outermost linear list (which becomes the current linear list) the empty list. The procedure frees the memory allocated for the list items.

#### Arguments
* **The_List**. List to make empty.
#### Exceptions
None.

### Text_2_List
#### Specification
```ada
   procedure   Text_2_List(
                  From_Text      : in     List_Text;
                  To_List        : in out List'Class);
```
#### Purpose
This procedure converts the text representation of a list into the private list representation. It establishes the current (and outermost) linear list of `To_List` to be a named, unnamed, or empty list. The individual list items are classified according to their text representation. Whitespace is allowed between syntactic elements in the value of the parameter `From_Text`.

#### Arguments
* **From_Text**. Text representation that is converted to list.
* **To_List**. The list, that after the conversion will hold the items in the text representation. Its current list will be the outermost list.

#### Exceptions
* **CryptAda_Storage_Error** if an error is raised when allocating space for the list items items.
* **CryptAda_Syntax_Error** if `From_Text` is not a syntactically correct list text.
* **CryptAda_Overflow_Error** if `From_Text` exceeds the maximum number of items for a list.

#### Examples
```ada
declare
   LT      : constant List_Text := "(Hello => Hi, World => ""Earth"")";
   L       : List;
begin
   Text_2_List(LT, L);
end;
```

### List_2_Text
#### Specification
```ada
   function    List_2_Text(
                  The_List       : in     List'Class)
      return   List_Text;
```
#### Purpose
This function returns the text representation of `The_List` current linear list.

#### Arguments
* **The_List**. List whose current linear list text representation is to be returned.

#### Returned value
List_Text value containing the text representation of `The_List` current linear list.

#### Exceptions
None.

### Is_Equal
#### Specification
```ada
   function    Is_Equal(
                  Left           : in     List'Class;
                  Right          : in     List'Class)
      return   Boolean;
```
#### Purpose
This function compares for equality the current linear lists of two list objects returning the result of the equality test.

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

Care should be taken when comparing lists containing floating point items.

#### Arguments
* **Left**. First list object whose current linear list is to be compared.
* **Right**. Second list object whose current linear list is to be compared.

#### Returned value
Boolean value indicating the result of the equality test.

#### Exceptions
None.

### Delete
#### Specification
```ada
   procedure   Delete(
                  From_List      : in out List'Class;
                  At_Position    : in     Position_Count);

   procedure   Delete(
                  From_List      : in out List'Class;
                  Item_Name      : in     Identifier'Class);

   procedure   Delete(
                  From_List      : in out List'Class;
                  Item_Name      : in     Identifier_Text);
```
#### Purpose
Deletes a specified item from the current linear list of a list object. 

Three overloaded procedures are provided that allow to identify the item to delete by position (for both named and unnamed lists) or by name (for named lists) by using either an `Identifier` object or an `Identifier_Text` value.

#### Arguments
* **From_List**. List object from which the designated item is to be deleted.
* **At_Position**. (First overloaded form) Position_Count value that specifies the position of the item to delete.
* **Item_Name**. (Second overloaded form) Identifier object with the name of the item to delete.
* **Item_Name**. (Third overloaded form) Identifier_Text value with the name of the item to delete.

#### Exceptions
* **CryptAda_List_Kind_Error** if `From_List` current list is Empty.
* **CryptAda_Index_Error** if `At_Position` is not a valid position in `From_List`.
* **CryptAda_Syntax_Error** if the Identifier_Text (third overloaded form) does not conform the syntax for identifiers.
* **CryptAda_Identifier_Error** if the identifier (second overloaded form) is a null identifier.
* **CryptAda_Named_List_Error** (second or third overloaded forms) if `From_List` current list is an unnamed list.
* **CryptAda_Item_Not_Found_Error** (second or third overloaded forms) if `From_List` current list does not contain an item with `Item_Name`.

### Get_List_Kind
#### Specification
```ada
   function    Get_List_Kind(
                  Of_List        : in        List'Class)
      return   List_Kind;
```
#### Purpose
This function returns the kind of list of a the current linear list of a given `List` object.

#### Arguments
* **Of_List**. List object whose current linear list kind is to be returned.

#### Returned value
List_Kind enumeration value that identifies the kind of the current linear list `Of_List`.

#### Exceptions
None.

### Get_Item_Kind
#### Specification
```ada
   function    Get_Item_Kind(
                  In_List        : in     List'Class;
                  At_Position    : in     Position_Count)
      return   Item_Kind;

   function    Get_Item_Kind(
                  In_List        : in     List'Class;
                  Item_Name      : in     Identifier'Class)
      return   Item_Kind;

   function    Get_Item_Kind(
                  In_List        : in     List'Class;
                  Item_Name      : in     Identifier_Text)
      return   Item_Kind;
```
#### Purpose
These functions return the kind of a specified item that belongs to the current linear list of a given `List` object.

Three overloaded functions are provided that allow to query the kind of the item by position (for both named and unnamed lists) or by name (for named lists) by using either an `Identifier` object or an `Identifier_Text` value.

#### Arguments
* **In_List**. List object whose current linear list contains the item whose kind is to be returned.
* **At_Position**. (First overloaded form) Position_Count value that specifies the position of the item.
* **Item_Name**. (Second overloaded form) Identifier object with the name of the item.
* **Item_Name**. (Third overloaded form) Identifier_Text value with the name of the item.

#### Returned value
Item_Kind enumeration value that identifies the kind of the item.

#### Exceptions
* **CryptAda_List_Kind_Error** if `In_List` current list is Empty.
* **CryptAda_Index_Error** if `At_Position` is not a valid position in `In_List`.
* **CryptAda_Syntax_Error** if the Identifier_Text (third overloaded form) does not conform the syntax for identifiers.
* **CryptAda_Identifier_Error** if the identifier (second overloaded form) is a null identifier.
* **CryptAda_Named_List_Error** (second or third overloaded forms) if `In_List` current list is an unnamed list.
* **CryptAda_Item_Not_Found_Error** (second or third overloaded forms) if `In_List` current list does not contain an item with `Item_Name`.

### Splice
#### Specification
```ada
   procedure   Splice(
                  In_List        : in out List'Class;
                  At_Position    : in     Insert_Count;
                  The_List       : in     List'Class);
```
#### Purpose
Inserts all the items from the current list of a list object at a specific position in the current list of another list object. Inserted items will preserve the order and after the insertion, modifications on either list do not affect the other.

#### Arguments
* **In_List**. List object in whose current linear list the items will be inserted.
* **At_Position**. Insert_Count value that specifies the position where the insertion will take place (0 means before the first item).
* **The_List**. List whose current linear list items will be inserted In_List.

#### Exceptions
* **CryptAda_List_Kind_Error** if current lists `In_List` and `The_List` are not of the same kind and neither of them is empty.
* **CryptAda_Index_Error** if `At_Position` is not a valid insertion position in `In_List`.
* **CryptAda_Named_List_Error** if current list of `In_List` and `The_List` are both named and contain an item with the same name.
* **CryptAda_Overflow_Error** if, after the insertion, `In_List` becomes larger than the maximum size allowed for lists.

### Concatenate
#### Specification
```ada
   procedure   Concatenate(
                  Front          : in     List'Class;
                  Back           : in     List'Class;
                  Result         : in out List'Class);
```
#### Purpose
This procedure concatenates the current list of `Back` at the end of the current list of `Front` returning the resulting list in `Result` whose current and outermost list will become the result of concatenation. `Front` and `Back` are not changed by the operation and any subsequent change in any of the lists will affect the others.

`Front` and `Back` current lists must be of the same kind or one of them must be empty.

#### Arguments
* **Front**. List object in whose current linear list will be the front part of the concatenated list.
* **Back**. List object in whose current linear list will be the back part of the concatenated list.
* **Result**. List object which will contain the concatenation result.

#### Exceptions
* **CryptAda_List_Kind_Error** if current lists of `Front` and `Back` are not of the same kind and neither of them is empty.
* **CryptAda_Named_List_Error** if current lists of `Front` and `Back` are both named and contain an item with the same name.
* **CryptAda_Overflow_Error** if the concatenation result will exceed the maximum number of items allowed for a List object.

### Extract_List
#### Specification
```ada
   procedure   Extract_List(
                  From_List      : in     List'Class;
                  Start_Position : in     Position_Count;
                  End_Position   : in     Position_Count;
                  Result         : in out List'Class);
```
#### Purpose
This procedure extracts a sequence of items from the current list of `From_List`, forming a new list from them. The items to be extracted are those in the positions from `Start_Position` through `End_Position` inclusive. The procedure copies the items `From_List` to `Result` leaving `From_List` unmodified. Subsequent modifications to the value of `From_List` or `Result` will not affect either of the other (unmodified) lists.

#### Arguments
* **From_List**. List object from whose current linear list the items are to be extracted.
* **Start_Position**. Position of the first item to extract.
* **End_Position**. Position of the last item to extract.
* **Result**. List object which will contain the extract result.

#### Exceptions
* **CryptAda_Index_Error** if `Start_Position` or `End_Position` are greater than the number of items in `From_List` or if `Start_Position` is greater than `End_Position`.

### Number_Of_Items
#### Specification
```ada
   function    Number_Of_Items(
                  In_List        : in     List'Class)
      return   List_Size;
```
#### Purpose
Returns the number of items in the current linear list of `In_List`.

#### Arguments
* **In_List**. List object to query for the number of items in its current list.

#### Returned value
`List_Size` value with the number of items in the current list of `In_List`.

#### Exceptions
None.

### Position_Of_Current_List
#### Specification
```ada
   function    Position_Of_Current_List(
                  In_List        : in     List'Class)
      return   Position_Count;
```
#### Purpose
Returns the position that current list of `In_List` occupies in its parent list.

#### Arguments
* **In_List**. List object to query for the position of its current list.

#### Returned value
`Position_Count` value with the position of the the current list of `In_List` within its parent list.

#### Exceptions
* **CryptAda_Index_Error** if `In_List` current list is the outermost list.

### Current_List_Is_Outermost
#### Specification
```ada
   function    Current_List_Is_Outermost(
                  Of_List        : in     List'Class)
      return   Boolean;
```
#### Purpose
Checks whether or not the current list of `Of_List` is the outermost list.

#### Arguments
* **Of_List**. List object to query.

#### Returned value
`Boolean` value that indicates whether or not the current list `Of_List` is the outermost list.

#### Exceptions
None.

### Make_Containing_List_Current
#### Specification
```ada
   procedure   Make_Containing_List_Current(
                  In_List        : in out List'Class);
```
#### Purpose
This procedure causes the innermost list containing the current linear list of `In_List` to become the (new) current linear list.

#### Arguments
* **In_List**. List object to change its current linear list.

#### Exceptions
* **CryptAda_Index_Error** if current linear list in `In_List` is the outermost list.

### Make_List_Item_Current
#### Specification
```ada
   procedure   Make_List_Item_Current(
                  In_List        : in out List'Class;
                  At_Position    : in     Position_Count);

   procedure   Make_List_Item_Current(
                  In_List        : in out List'Class;
                  Item_Name      : in     Identifier'Class);

   procedure   Make_List_Item_Current(
                  In_List        : in out List'Class;
                  Item_Name      : in     Identifier_Text);
```
#### Purpose
This procedure causes the list value of an item in the current linear list of LIST to become the (new) current linear list.

Three overloaded procedures are provided that allow to identify the list item to make current by position (for both named and unnamed lists) or by name (for named lists) by using either an `Identifier` object or an `Identifier_Text` value.

#### Arguments
* **In_List**. List object.
* **At_Position**. (First overloaded form) Position_Count value that specifies the position of the list item that will become the new current list.
* **Item_Name**. (Second overloaded form) Identifier object with the name of the list item that will become the new current list.
* **Item_Name**. (Third overloaded form) Identifier_Text value with the name of the list item that will become the new current list.

#### Exceptions
* **CryptAda_List_Kind_Error** if `In_List` current list is Empty.
* **CryptAda_Index_Error** if `At_Position` is not a valid position in `In_List` current list.
* **CryptAda_Syntax_Error** if the Identifier_Text (third overloaded form) does not conform the syntax for identifiers.
* **CryptAda_Identifier_Error** if the identifier (second overloaded form) is a null identifier.
* **CryptAda_Named_List_Error** (second or third overloaded forms) if `In_List` current list is an unnamed list.
* **CryptAda_Item_Kind_Error** if the designated item is not a list item.
* **CryptAda_Item_Not_Found_Error** (second or third overloaded forms) if `In_List` current list does not contain an item with `Item_Name` name.

### Get_Item_Name
#### Specification
```ada
   procedure   Get_Item_Name(
                  In_List        : in     List'Class;
                  At_Position    : in     Position_Count;
                  Name           : in out Identifier'Class);
```
#### Purpose
Gets the name of a list item given its position.

#### Arguments
* **In_List**. List object to query.
* **At_Position**. Position of the item whose name is to be obtained.
* **Name**. Identifier with the item name returned by the procedure.

#### Exceptions
* **CryptAda_List_Kind_Error** if `In_List` current list is Unnamed.
* **CryptAda_Index_Error** if `At_Position` is not a valid position in `In_List` current list.

### Get_Item_Position
#### Specification
```ada
   function    Get_Item_Position(
                  In_List        : in     List'Class;
                  With_Name      : in     Identifier'Class)
      return   Position_Count;

   function    Get_Item_Position(
                  In_List        : in     List'Class;
                  With_Name      : in     Identifier_Text)
      return   Position_Count;
```
#### Purpose
Gets the position of a item within the current list of a list given its name.

Two overloaded forms are provided that allow to provide the item name either as an Identifier object or as an Identifier_Text value.

#### Arguments
* **In_List**. List object to query.
* **With_Name**. (First overloaded form) Identifier with the name of the item to obtain the position.
* **With_Name**. (Second overloaded form) Identifier_Text with the name of the item to obtain the position.

### Returned value
Returns a `Position_Count` value with the position that the item occupies `In_List` current list.

#### Exceptions
* **CryptAda_List_Kind_Error** if `In_List` current list is Empty.
* **CryptAda_Syntax_Error** (Second overloaded form) if `With_Name` is not a syntactically valid identifier.
* **CryptAda_Identifier_Error** (First overloaded form) if `With_Name` is a null identifier.
* **CryptAda_Named_List_Error** if `In_List` current list is Unnamed.
* **CryptAda_Item_Not_Found_Error** if `In_List` current list does not contain an item with `With_Name` name.

### Contains_Item
#### Specification
```ada
   function    Contains_Item(
                  The_List       : in     List'Class;
                  With_Name      : in     Identifier'Class)
      return   Boolean;

   function    Contains_Item(
                  The_List       : in     List'Class;
                  With_Name      : in     Identifier_Text)
      return   Boolean;
```
#### Purpose
Checks if the current list of a list object contains an item given its name.

Two overloaded forms are provided that allow to provide the item name either as an Identifier object or as an Identifier_Text value.

#### Arguments
* **The_List**. List object to query.
* **With_Name**. (First overloaded form) Identifier with the name of the item to check for existence.
* **With_Name**. (Second overloaded form) Identifier_Text with the name of the item to check for existence.

### Returned value
Returns a `Boolean` value that indicates whether or not The_List current list contains an item with `With_Name` name.

#### Exceptions
* **CryptAda_List_Kind_Error** if `The_List` current list is Empty.
* **CryptAda_Syntax_Error** (Second overloaded form) if `With_Name` is not a syntactically valid identifier.
* **CryptAda_Identifier_Error** (First overloaded form) if `With_Name` is a null identifier.
* **CryptAda_Named_List_Error** if `The_List` current list is Unnamed.
