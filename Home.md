Welcome to the x11-client wiki!

# Generating classes

Protocol classes are generated using the xcb xmls.

# XObject

A struct, union, event, error, request, or reply. An XObject is composed of a protocol of XUnits. The XUnits are an ordered list of the data that makes up the protocol for the XObject.

XObjects are converted to a JavaType.

# XUnit

A unit of the protocol. This can be

* field
* list
* padding
* alignment

All XUnits can be converted to a JavaUnit.

# XUnitField

A field within an XObject. The type refers to an XType.

## Optional maskEnumType

When this field is set the field has a mask enum. The type is used to read and write the value but the field is a mask which switches on features described in the enum.

## Optional enumType

When this field is set the field represents an enum. The type is used to read and write but the value represents an enum value.

# XUnitList

A list within an XObject. has similar features of a XUnitField. 

Contains an expression for the size of the list.

# XType

The field type or list type. Can be a primative, enum, or XObject.

JavaUnits for fields and lists are created from a resolved XType for the field or list. XType provides the type info while the field provides the name within the object.

# XResult

Contains all of the imports, xids, xidunions, structs, unions, enums, events, errors, requests, replys for an xcb file. It is capable of resolving a type name into an XType.

# JavaType

# JavaUnit

Provides methods to create a JavaProperty from a field or a JavaListProperty from a list.



