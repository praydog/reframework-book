# REField

## Methods
### `self:get_name()`
### `self:get_type()`
Returns an [RETypeDefinition](RETypeDefinition.md)*.
### `self:get_offset_from_base()`
### `self:get_offset_from_fieldptr()`
### `self:get_declaring_type()`
### `self:get_flags()`
### `self:is_static()`
### `self:is_literal()`
### `self:get_data(obj)`
Returns the data contained in the field for `obj`. 

`obj` can be any of the following type:
  - `nil`, if the field is static
  - [REManagedObject](REManagedObject.md)*
  - `void*` pointing to a [REManagedObject](REManagedObject.md) or [ValueType](ValueType.md)

For a literal (`const`) `System.String` field, returns the constant's text as a Lua string. The same goes for [REManagedObject:get_field](REManagedObject.md#selfget_fieldname) and `obj.field_name`.
