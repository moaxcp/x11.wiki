Welcome to the x11-client wiki!

# Generating classes

Protocol classes are generated using the xcb xmls.

# XObject

# XUnit

A unit of the protocol. This can be

* field
* list
* padding
* alignment

Can be converted to a JavaUnit.

# XUnitField

A field within an XObject.

Can be primative, an XEnum, or an XObject.

# XUnitList

A list within an XObject. Can be of primatives, enums, or XObjects.

Contains an expression of the size.

# XType

The field type or list type. JavaUnits are created from an XType for a given field.

