Welcome to the x11-client wiki!

# Generating classes

Protocol classes are generated using the xcb xmls.

# XObject

A struct, union, event, error, request, or reply. An XObject is composed of a protocol of XUnits. The XUnits are an ordered list of the data that makes up the protocol for the XObject.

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

A list within an XObject. Can be of primatives, enums, or XObjects.

Contains an expression of the size.

# XType

The field type or list type.


JavaUnits are created from an XType for a given field.

