# Notes on Return Types

This page refers to functions like:
* [sdk.call_native_func](../sdk.md#sdkcall_native_funcobject-type_definition-method_name-args)
* [sdk.call_object_func](../sdk.md#sdkcall_object_funcmanaged_object-method_name-args)
* [sdk.get_native_field](../sdk.md#sdkget_native_fieldobject-type_definition-field_name)
* [REManagedObject:call](../types/REManagedObject.md#selfcallmethod_name-args)
* [REManagedObject:get_field](../types/REManagedObject.md#selfget_fieldname)

These functions have auto conversions for some types:
* `System.String`
    * Gets converted to a normal lua string
* `System.Int`, `System.UInt`, `System.Boolean`, `System.Single` types
    * Gets converted to native lua equivalents
* `via.vec2`, `via.vec3`, `via.vec4`
    * Gets converted to [Vector2f](../types/VectorXf.md), [Vector3f](../types/VectorXf.md), [Vector4f](../types/VectorXf.md)
* `via.mat4`
    * Gets converted to [Matrix4x4f](../types/Matrix4x4f.md)
* `via.quat`
    * Gets converted to [Quaternion](../types/Quaternion.md)
* `System.SByte`, `System.Byte`, `System.Int16`, `System.UInt16`, `System.Int32`, `System.UInt32`, `System.Int64`, `System.UInt64`
    * Gets converted to native Lua number
* `System.Double`
    * Gets converted to native Lua number (float)
