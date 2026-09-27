# Math

`#include "Aquila/Foundation/Math/Math.h"`, namespace `Aquila::Math`.

Use these instead of calling glm or `<cmath>` directly. Most functions work on scalars and on vectors.

```cpp
Vec3 direction = Math::normalize(target - position);
F32 angle = Math::radians(45.F);
Vec2 snapped = Math::round(position);
F32 blend = Math::clamp(t, 0.F, 1.F);
```

## Types

`#include "Aquila/Foundation/Math/MathTypes.h"`

| Type | Is |
|------|----|
| `Vec2`, `Vec3`, `Vec4` | `glm::vec2/3/4` |
| `Ivec2`, `Ivec3`, `Ivec4` | Integer vectors |
| `Uvec2`, `Uvec3`, `Uvec4` | Unsigned vectors |
| `Mat3`, `Mat4` | `glm::mat3/4` |
| `Quaternion` | `glm::quat` |

`Mat4{}` is the zero matrix. Write `Mat4(1.F)` for the identity.

## Constants

| Name | Value |
|------|-------|
| `PI` | 3.14159... |
| `TAU` | `2 * PI` |
| `HALF_PI` | `PI / 2` |
| `EPSILON` | `1e-6` |
| `DEG_TO_RAD`, `RAD_TO_DEG` | Conversion factors |

## Scalars and vectors

| Function | Description |
|----------|-------------|
| `min(a, b)`, `max(a, b)` | Smaller or larger, per component |
| `clamp(value, min, max)` | Keeps `value` in range |
| `abs(v)`, `sign(v)` | Absolute value, sign |
| `floor(v)`, `ceil(v)`, `round(v)`, `fract(v)` | Rounding |
| `sqrt(v)`, `pow(base, exp)` | Roots and powers |
| `lerp(a, b, t)` | Linear blend, `t` from 0 to 1 |
| `smooth_step(edge0, edge1, x)` | Smooth 0 to 1 curve |
| `approx_equal(a, b, epsilon = EPSILON)` | Floats nearly equal |
| `mod(a, b)` | Remainder that is never negative for positive `b` |

## Angles

All in radians unless the name says otherwise.

| Function | Description |
|----------|-------------|
| `radians(degrees)`, `degrees(radians)` | Conversion, scalars or vectors |
| `sin(a)`, `cos(a)`, `tan(a)` | Trigonometry |
| `atan2(y, x)` | Angle of a 2D direction |
| `normalize_angle(a)` | Wraps into `[0, TAU)` |
| `angle_difference(a, b)` | Shortest signed turn from `a` to `b`, in `[-PI, PI)` |

## Vectors

| Function | Description |
|----------|-------------|
| `dot(a, b)` | Dot product |
| `cross(Vec3 a, Vec3 b)` | Cross product |
| `cross(Vec2 a, Vec2 b)` | 2D cross product, a scalar. Positive when `b` turns counter-clockwise from `a` in a y-up space. |
| `length(v)`, `length_sq(v)` | Length, squared length |
| `normalize(v)` | Unit vector |
| `distance(a, b)` | Distance between points |
| `reflect(v, normal)`, `refract(v, normal, eta)` | Reflection and refraction |

## Matrices and rotations

| Function | Description |
|----------|-------------|
| `inverse(m)` | Inverse of a `Mat3`, `Mat4` or `Quaternion` |
| `transpose(m)` | Transpose |
| `angle_axis(angle, axis)` | Rotation of `angle` radians around `axis` |

## Cameras

Vulkan conventions: depth goes from 0 to 1.

| Function | Description |
|----------|-------------|
| `perspective_vulkan(fov_y, aspect, near, far)` | Perspective projection. The engine flips `[1][1]` for Vulkan's y-down screen. |
| `infinite_perspective_vulkan(fov_y, aspect, near)` | Perspective with no far plane |
| `ortho_vulkan(left, right, bottom, top, near, far)` | Orthographic projection |
| `look_at(position, target, up)` | View matrix looking at a point |
| `look_in_direction(position, direction, up = (0, -1, 0))` | View matrix looking along a direction |
| `view_from_euler(position, rotation)` | View matrix from Euler angles |
| `view_from_basis(right, up, forward, position)` | View matrix from three axes |
| `inverse_view(view, position)` | Camera to world matrix of a view matrix |
| `extract_frustum_corners(view_projection)` | The 8 world-space corners of a frustum |

## Geometry

| Function | Description |
|----------|-------------|
| `distance_to_plane(point, normal, plane_point)` | Signed distance |
| `project_onto_plane(point, normal, plane_point)` | Closest point on the plane |
| `distance_to_segment(point, a, b)` | 2D distance from a point to a line segment |
| `barycentric(p, a, b, c)` | Barycentric coordinates of `p` in a triangle |
| `signed_volume(a, b, c, d)` | Signed volume of a tetrahedron |

## Rect

`#include "Aquila/Foundation/Math/Rect.h"`

A 2D rectangle with `position` (top left) and `size`, in pixels.

| Method | Description |
|--------|-------------|
| `left()`, `top()`, `right()`, `bottom()` | Edges |
| `width()`, `height()`, `center()` | Size and center |
| `contains(point)` | Is the point inside |
| `overlaps(other)` | Do the rectangles touch |
| `intersect(other)` | The overlapping part |
| `Union(other)` | The rectangle around both |
| `is_empty()` | Zero or negative size |

`Aquila/Foundation/Math/Geometry/` also has `Ray`, `AABB` and `Bezier`, and `Acceleration/BVH.h` has a bounding volume hierarchy.
