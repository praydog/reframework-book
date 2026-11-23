# Quaternion

## Constructors

### `Quaternion.new()`
Creates a zero quaternion.

### `Quaternion.new(w, x, y, z)`
Creates a quaternion from individual components.

### `Quaternion.new(Vector3f)`
Creates a quaternion from Euler angles.

## Static Methods

### `Quaternion.identity()`
Returns the identity quaternion.

## Fields

### `x: number`
The X component of the `Quaternion`.

### `y: number`
The Y component of the `Quaternion`.

### `z: number`
The Z component of the `Quaternion`.

### `w: number`
The W component of the `Quaternion`.

## Methods

### `self:to_mat4()`
Returns a [Matrix4x4f](Matrix4x4f.md) built from `self`.

### `self:to_euler()`
Returns a [Vector3f](VectorXf.md) representing the Euler angles for this Quaternion.

### `self:inverse()`
Returns a `Quaternion` that is the inverse of `self`.

### `self:invert()`
Inverts `self`. Returns nothing.

### `self:normalize()`
Normalizes `self`. Returns nothing.

### `self:normalized()`
Returns a `Quaternion` that is the normalization of `self`.

### `self:slerp(other, t)`
Returns a `Quaternion` that is the spherical linear interpolation between `self` and `other` with the given `t`.

### `self:dot(other)`
Returns the dot product between `self` and `other`.

### `self:length()`
Returns the length of `self`.

### `self:conjugate()`
Returns a `Quaternion` that is the conjugate of `self`.

### `self:clone()`
Returns a copy of `self`.

## Meta-methods

### `Quaternion * Quaternion`
`Quaternion` multiplication.

### `Quaternion * Vector3f`
`Quaternion` [Vector3f](VectorXf.md) multiplication.

### `Quaternion * Vector4f`
`Quaternion` [Vector4f](VectorXf.md) multiplication.

### `Quaternion[i]`
`Quaternion` element indexing (read). Valid range is `[0, 4)`. An index outside the range returns `nil`.

### `Quaternion[i] = float`
`Quaternion` element assignment (write). Sets component `i` to the given float. An index outside `[0, 4)` raises an error.
