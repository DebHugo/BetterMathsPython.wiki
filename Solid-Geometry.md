![Wiki Solid Geometry](https://github.com/Dhaiven/BetterMath/blob/main/images/wiki/5.png "Title")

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
coplanar | Checks if the vector is coplanar with two other vectors. | u (Vector): The first vector. / v (Vector): The second vector. | bool: True if the vector is coplanar with u and v, False otherwise.
inPlane | Checks if the vector is in the plane. | plane (object): The plane. | bool: If the vector is in the plane.
norm | Calculate the norm of the vector. | None | The norm of the vector.

## Point

A point in a 3d space.

### Arguments

* x
* y
* z

### Methods

Name | Description | Arguments | Returns
--- | --- | --- | ---
vector | Calculates the vector between the current point and the given point. | point: The point to calculate the vector to. | Vector: A Vector object representing the vector between the two points.

## Plane

Represents a plane in three-dimensional space.

### Attributes

* i (Vector): The vector representing the direction of the i-axis.
* j (Vector): The vector representing the direction of the j-axis.

### Raises

* ValueError: If the vectors i, j, and k are coplanar.

### Methods

Name | Description | Arguments | Returns
--- | --- | --- | ---
pointInPlane | Determines if a given point lies in the plane. | point (Point): The point to check. | bool: True if the point lies in the plane, False otherwise.

## Line

Represents a line in three-dimensional space.

### Attributes

* point (Point): A point on the line.
* vector (Vector): The direction vector of the line.

### Methods

Name | Description | Arguments | Returns
--- | --- | --- | ---
point | Checks if a given point lies on the line. | point (Point): The point to be checked. | bool: True if the point lies on the line, False otherwise.

## CoordinateSystem

Represents a coordinate system in three-dimensional space.

### Attributes

* point (Point): The origin point of the coordinate system.
* i (Vector): The first basis vector of the coordinate system.
* j (Vector): The second basis vector of the coordinate system.
* k (Vector): The third basis vector of the coordinate system.

### Raises

* ValueError: If i, j, and k are coplanar.

### Methods

Name | Description | Returns
--- | --- | ---
isOrthonormal | Check if the system is orthonormal. | bool: True if the vectors are orthonormal, False otherwise.

# Functions

### collinear

Check if two vectors are collinear.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.

Returns:
* tuple[bool, object]: A tuple containing a boolean value indicating whether the vectors are collinear,
and the scaling factor 'k' if they are collinear, or None if they are not collinear.

### coplanar

Check if three vectors are coplanar.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.
* w (Vector): The third vector.

Returns:
* bool: True if the vectors are coplanar, False otherwise.

### inPlane

Check if the vector is in the plane.

Args:
* u (Vector): The vector.
* plane (Plane): The plane.

Returns:
* Vector: The intersection point between the vector and the plane.

### solveSystem

Solves a system of equations.

Args:
* equations (list[str]): A list of equations.

Returns:
* list: A list of solutions.

Raises:
* ValueError: If the equations list contains less than 2 equations.

### pointsVector

Calculates the vector between two points.

Args:
* pointA (Point): The starting point.
* pointB (Point): The ending point.

Returns:
* Vector: The vector between pointA and pointB.

### pointInLine

Check if a point lies on a line.

Args:
* point (Point): The point to check.
* line (Line): The line to check.

Returns:
* bool: True if the point lies on the line, False otherwise.

### pointInPlane

Check if a point lies on a plane.

Args:
* point (Point): The point to check.
* plane (Plane): The plane to check against.

Returns:
* bool: True if the point lies on the plane, False otherwise.

### norm

Calculate the norm (magnitude) of a vector.

Args:
* u (Vector): The vector for which to calculate the norm.

Returns:
* float: The magnitude of the vector.

### coordinatesScalar

Calculates the scalar product of two vectors using the coordinates.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.

Returns:
* float: The scalar product of the two vectors.

### normScalar

Calculates the norm scalar of two vectors.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.

Returns:
* float: The norm scalar value.

### findAngle

Calculates the angle between two vectors.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.
* type (int, optional): The type of angle calculation. Defaults to 0.

Returns:
* float: The angle between the two vectors in radians.

### orthogonalVectors

Check if two vectors are orthogonal.

Args:
* u (Vector): The first vector.
* v (Vector): The second vector.

Returns:
* bool: True if the vectors are orthogonal, False otherwise.

### orthogonalLines

Checks if two lines are orthogonal.

Args:
* d (Line): The first line.
* D (Line): The second line.

Returns:
* bool: True if the lines are orthogonal, False otherwise.

### orthogonalLinePlane

Checks if a line is orthogonal to a plane.

Args:
* d (Line): The line to check.
* P (Plane): The plane to check.

Returns:
* bool: True if the line is orthogonal to the plane, False otherwise.

### normalVector

Determines if the given vector `n` is a normal vector to the plane `P`.
If it is, the normal vector of `P` is set to `n`.

Args:
* n (Vector): The vector to check.
* P (Plane): The plane to check against.

Returns:
* bool: True if `n` is a normal vector to `P`, False otherwise.

### createNormalVector

Creates a normal vector to a plane.

Args:
* P (Plane): The plane.

Returns:
* Vector: The normal vector to the plane.

### perpendicularPlanes

Checks if two planes are perpendicular to each other.

Args:
* P1 (Plane): The first plane.
* P2 (Plane): The second plane.

Returns:
* bool: True if the planes are perpendicular, False otherwise.

Raises:
* ValueError: If the normal vector is not specified for either plane.

### cartesianEquation

Returns the Cartesian equation of a plane.

Args:
* P (Plane): The plane.

Returns:
* str: The Cartesian equation of the plane.