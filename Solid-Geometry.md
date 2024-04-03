Please note that every method in this submodule is calable outside of a class.
Example: `u.collinear(v)` --> `collinear(u,v)`

# Classes

## Vector

A vector in a 3d space.

### Arguments

* x
* y
* z

### Methods

Name | Description | Arguments | Returns
--- | --- | --- | ---
collinear | Checks if the vector is collinear with another vector. | u (Vector): The other vector to check collinearity with. | tuple[bool, object]: A tuple containing a boolean value indicating collinearity and the collinear vector.
coplanar | Checks if the vector is coplanar with two other vectors. | u (Vector): The first vector. / v (Vector): The second vector. | bool: True if the vector is coplanar with u and v, False otherwise.
