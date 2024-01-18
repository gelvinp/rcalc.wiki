# Operators

as of RCalc version 2.0.0.stable.official (cb2edf)

#### Abs

- Computes the absolute value of arg0.
- [Accepts 1 argument](#abs-1)
- [Examples](#abs-2)

#### Add

- Adds two values together.
- [Accepts 2 arguments](#add-1)
- [Examples](#add-2)

#### Cbrt

- Takes the cube root of arg0.
- [Accepts 1 argument](#cbrt-1)
- [Examples](#cbrt-2)

#### Ceil

- Calculates the nearest integer not less than the given value.
- [Accepts 1 argument](#ceil-1)
- [Examples](#ceil-2)

#### Concat

- Joins two values together.
- [Accepts 2 arguments](#concat-1)
- [Examples](#concat-2)

#### Convert

- Converts arg0 between units arg1 and arg2 within the same family.
- [Accepts 3 arguments](#convert-1)
- [Examples](#convert-2)

#### Cube

- Raise arg0 to the power of 3.
- [Accepts 1 argument](#cube-1)
- [Examples](#cube-2)

#### Div

- Divides two values.
- [Accepts 2 arguments](#div-1)
- [Examples](#div-2)

#### Exp

- Calculates e to the power of arg0.
- [Accepts 1 argument](#exp-1)
- [Examples](#exp-2)

#### Fact

- Calculates the factorial of an integer.
- [Accepts 1 argument](#fact-1)
- [Examples](#fact-2)

#### Floor

- Calculates the nearest integer not greater than the given value.
- [Accepts 1 argument](#floor-1)
- [Examples](#floor-2)

#### Frac

- Calculates the fractional component with the same sign as arg0.
- [Accepts 1 argument](#frac-1)
- [Examples](#frac-2)

#### Gamma

- Calculates the gamma function of a given number.
- [Accepts 1 argument](#gamma-1)
- [Examples](#gamma-2)

#### Ln

- Calculates natural log of arg0.
- [Accepts 1 argument](#ln-1)
- [Examples](#ln-2)

#### Log

- Calculates log base arg0 of arg1.
- [Accepts 2 arguments](#log-1)
- [Examples](#log-2)

#### Mat2

- Creates the Mat2 from row-major Vec2s {vec0, vec1}.
- [Accepts 2 arguments](#mat2-1)
- [Examples](#mat2-2)

#### Mat3

- Creates the Mat3 from row-major Vec3s {vec0, vec1, vec2}.
- [Accepts 3 arguments](#mat3-1)
- [Examples](#mat3-2)

#### Mat4

- Creates the Mat4 from row-major Vec4s {vec0, vec1, vec2, vec3}.
- [Accepts 4 arguments](#mat4-1)
- [Examples](#mat4-2)

#### Mod

- Computes the remainder when dividing arg0 by arg1.
- [Accepts 2 arguments](#mod-1)
- [Examples](#mod-2)

#### Mul

- Multiplies two values together.
- [Accepts 2 arguments](#mul-1)
- [Examples](#mul-2)

#### Neg

- Negates arg0.
- [Accepts 1 argument](#neg-1)
- [Examples](#neg-2)

#### Pow

- Raise arg0 to the power of arg1.
- [Accepts 2 arguments](#pow-1)
- [Examples](#pow-2)

#### Quot

- Computes the integer quotient when dividing arg0 by arg1.
- [Accepts 2 arguments](#quot-1)
- [Examples](#quot-2)

#### Round

- Calculates the nearest integer to the given value, rounding halfway cases away from zero.
- [Accepts 1 argument](#round-1)
- [Examples](#round-2)

#### Sign

- Calculates 1 if the value is positive, -1 if the value is negative, and 0 otherwise.
- [Accepts 1 argument](#sign-1)
- [Examples](#sign-2)

#### Sqr

- Raise arg0 to the power of 2.
- [Accepts 1 argument](#sqr-1)
- [Examples](#sqr-2)

#### Sqrt

- Takes the square root of arg0.
- [Accepts 1 argument](#sqrt-1)
- [Examples](#sqrt-2)

#### Sub

- Subtracts two values.
- [Accepts 2 arguments](#sub-1)
- [Examples](#sub-2)

#### Trunc

- Calculates the nearest integer not greater in magnitude than the given value.
- [Accepts 1 argument](#trunc-1)
- [Examples](#trunc-2)

#### Vec2

- Creates the Vec2 [arg0, arg1].
- [Accepts 2 arguments](#vec2-1)
- [Examples](#vec2-2)

#### Vec3

- Creates the Vec3 [arg0, arg1, arg2].
- [Accepts 3 arguments](#vec3-1)
- [Examples](#vec3-2)

#### Vec4

- Creates the Vec4 [arg0, arg1, arg2, arg3].
- [Accepts 4 arguments](#vec4-1)
- [Examples](#vec4-2)

## Bitwise Operators

#### And

- Computes the bitwise and between arg0 and arg1
- [Accepts 2 arguments](#and-1)
- [Examples](#and-2)

#### Not

- Computes the bitwise inverse of arg0
- [Accepts 1 argument](#not-1)
- [Examples](#not-2)

#### Or

- Computes the bitwise or between arg0 and arg1
- [Accepts 2 arguments](#or-1)
- [Examples](#or-2)

#### Sll

- Shifts arg0 to the left bitwise by arg1 places
- [Accepts 2 arguments](#sll-1)
- [Examples](#sll-2)

#### Srl

- Shifts arg0 to the right bitwise by arg1 places
- [Accepts 2 arguments](#srl-1)
- [Examples](#srl-2)

#### Xor

- Computes the bitwise exclusive or between arg0 and arg1
- [Accepts 2 arguments](#xor-1)
- [Examples](#xor-2)

## Constant Operators

#### e

- The mathematical constant e.

#### Pi

- The mathematical constant Pi.

#### Tau

- The mathematical constant Tau.

## Display Operators

#### Bin

- Displays arg0 as binary
- [Accepts 1 argument](#bin-1)
- [Examples](#bin-2)

#### Dec

- Displays arg0 as decmial
- [Accepts 1 argument](#dec-1)
- [Examples](#dec-2)

#### Hex

- Displays arg0 as hexadecimal. Real vector components will be truncated.
- [Accepts 1 argument](#hex-1)
- [Examples](#hex-2)

#### Oct

- Displays arg0 as octal
- [Accepts 1 argument](#oct-1)
- [Examples](#oct-2)

## Matrix Operators

#### Col

- Get the zero-indexed column vector of a matrix.
- [Accepts 2 arguments](#col-1)
- [Examples](#col-2)

#### Det

- Calculates the determinant of arg0
- [Accepts 1 argument](#det-1)
- [Examples](#det-2)

#### IMat

- Create a square identity matrix of size arg0 (2, 3, or 4).
- [Accepts 1 argument](#imat-1)
- [Examples](#imat-2)

#### Inv

- Calculates the inverse matrix of arg0, if the determinate is non-zero
- [Accepts 1 argument](#inv-1)
- [Examples](#inv-2)

#### Resize

- Resize the matrix arg0 to be of size arg1 (2, 3, or 4).
- [Accepts 2 arguments](#resize-1)
- [Examples](#resize-2)

#### Rotmat

- Create a matrix representing the rotation by arg0 radians CCW around the origin.
- [Accepts 1 argument](#rotmat-1)
- [Examples](#rotmat-2)

#### Row

- Get the zero-indexed row vector of a matrix.
- [Accepts 2 arguments](#row-1)
- [Examples](#row-2)

#### Scalemat

- Create a matrix representing the scaling by arg0.
- [Accepts 1 argument](#scalemat-1)
- [Examples](#scalemat-2)

#### TPose

- Flips a matrix over its diagonal
- [Accepts 1 argument](#tpose-1)
- [Examples](#tpose-2)

#### Transmat

- Create a matrix representing the translation arg0.
- [Accepts 1 argument](#transmat-1)
- [Examples](#transmat-2)

## Range Operators

#### Range

- Generates a range of numbers from 0 to arg0 when arg0 is positive, and from 1 to +arg0 when arg0 is negative.
- [Accepts 1 argument](#range-1)
- [Examples](#range-2)

## Statistics Operators

#### Avg

- Calculate the average of the top arg0 values on the stack.
- [Accepts 1 argument](#avg-1)
- [Examples](#avg-2)

#### Max

- Calculate the maximum of the top arg0 values on the stack.
- [Accepts 1 argument](#max-1)
- [Examples](#max-2)

#### Median

- Calculate the median value of the top arg0 values on the stack.
- [Accepts 1 argument](#median-1)
- [Examples](#median-2)

#### Min

- Calculate the minimum of the top arg0 values on the stack.
- [Accepts 1 argument](#min-1)
- [Examples](#min-2)

#### NormDist

- Calculate the [average, population standard deviation] of the top arg0 values on the stack.
- [Accepts 1 argument](#normdist-1)
- [Examples](#normdist-2)

#### NPV

- Given the discount rate arg0, calculates the net present value of the top arg1 values on the stack.
- [Accepts 2 arguments](#npv-1)
- [Examples](#npv-2)

#### SampNormDist

- Calculate the [average, sample standard deviation] of the top arg0 values on the stack.
- [Accepts 1 argument](#sampnormdist-1)
- [Examples](#sampnormdist-2)

#### SampStdDev

- Calculate the sample standard deviation of the top arg0 values on the stack.
- [Accepts 1 argument](#sampstddev-1)
- [Examples](#sampstddev-2)

#### StdDev

- Calculate the population standard deviation of the top arg0 values on the stack.
- [Accepts 1 argument](#stddev-1)
- [Examples](#stddev-2)

#### Sum

- Calculate the sum of the top arg0 values on the stack.
- [Accepts 1 argument](#sum-1)
- [Examples](#sum-2)

## Trig Operators

#### Acos

- Computes the inverse cosine of arg0 (in radians).
- [Accepts 1 argument](#acos-1)
- [Examples](#acos-2)

#### Acosh

- Computes the inverse hyperbolic cosine of arg0 (in radians).
- [Accepts 1 argument](#acosh-1)
- [Examples](#acosh-2)

#### Asin

- Computes the inverse sine of arg0 (in radians).
- [Accepts 1 argument](#asin-1)
- [Examples](#asin-2)

#### Asinh

- Computes the inverse hyperbolic sine of arg0 (in radians).
- [Accepts 1 argument](#asinh-1)
- [Examples](#asinh-2)

#### Atan

- Computes the inverse tangent of arg0 (in radians).
- [Accepts 1 argument](#atan-1)
- [Examples](#atan-2)

#### Atanh

- Computes the inverse hyperbolic tangent of arg0 (in radians).
- [Accepts 1 argument](#atanh-1)
- [Examples](#atanh-2)

#### Cos

- Computes the cosine of arg0 (in radians).
- [Accepts 1 argument](#cos-1)
- [Examples](#cos-2)

#### Cosh

- Computes the hyperbolic cosine of arg0 (in radians).
- [Accepts 1 argument](#cosh-1)
- [Examples](#cosh-2)

#### Sin

- Computes the sine of arg0 (in radians).
- [Accepts 1 argument](#sin-1)
- [Examples](#sin-2)

#### Sinh

- Computes the hyperbolic sine of arg0 (in radians).
- [Accepts 1 argument](#sinh-1)
- [Examples](#sinh-2)

#### Tan

- Computes the tangent of arg0 (in radians).
- [Accepts 1 argument](#tan-1)
- [Examples](#tan-2)

#### Tanh

- Computes the hyperbolic tangent of arg0 (in radians).
- [Accepts 1 argument](#tanh-1)
- [Examples](#tanh-2)

## Vector Operators

#### Cross

- Calculates the cross product between Vec3s arg0 and arg1.
- [Accepts 2 arguments](#cross-1)
- [Examples](#cross-2)

#### Dot

- Calculates the dot product between vectors arg0 and arg1.
- [Accepts 2 arguments](#dot-1)
- [Examples](#dot-2)

#### Len

- Calculates the length of a vector.
- [Accepts 1 argument](#len-1)
- [Examples](#len-2)

#### Lensqr

- Calculates the length squared of a vector.
- [Accepts 1 argument](#lensqr-1)
- [Examples](#lensqr-2)

#### Norm

- Normalizes a vector.
- [Accepts 1 argument](#norm-1)
- [Examples](#norm-2)

#### Rev

- Reverses a vector.
- [Accepts 1 argument](#rev-1)
- [Examples](#rev-2)

## Allowed Types

#### Abs

  - Int
  - or BigInt
  - or Real
  - [Go Back](#abs)

#### Add

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - or Vec2, Vec2
  - or Vec3, Vec3
  - or Vec4, Vec4
  - or Mat2, Mat2
  - or Mat3, Mat3
  - or Mat4, Mat4
  - [Go Back](#add)

#### Cbrt

  - Int
  - or BigInt
  - or Real
  - [Go Back](#cbrt)

#### Ceil

  - Real
  - [Go Back](#ceil)

#### Concat

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or Int, Vec2
  - or Int, Vec3
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or BigInt, Vec2
  - or BigInt, Vec3
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - or Real, Vec2
  - or Real, Vec3
  - or Vec2, Int
  - or Vec2, BigInt
  - or Vec2, Real
  - or Vec2, Vec2
  - or Vec3, Int
  - or Vec3, BigInt
  - or Vec3, Real
  - [Go Back](#concat)

#### Convert

  - Int, Unit, Unit
  - or BigInt, Unit, Unit
  - or Real, Unit, Unit
  - or Vec2, Unit, Unit
  - or Vec3, Unit, Unit
  - or Vec4, Unit, Unit
  - [Go Back](#convert)

#### Cube

  - Int
  - or BigInt
  - or Real
  - [Go Back](#cube)

#### Div

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or Int, Mat2
  - or Int, Mat3
  - or Int, Mat4
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or BigInt, Mat2
  - or BigInt, Mat3
  - or BigInt, Mat4
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - or Real, Mat2
  - or Real, Mat3
  - or Real, Mat4
  - or Vec2, Int
  - or Vec2, BigInt
  - or Vec2, Real
  - or Vec2, Mat2
  - or Vec3, Int
  - or Vec3, BigInt
  - or Vec3, Real
  - or Vec3, Mat3
  - or Vec4, Int
  - or Vec4, BigInt
  - or Vec4, Real
  - or Vec4, Mat4
  - or Mat2, Int
  - or Mat2, BigInt
  - or Mat2, Real
  - or Mat2, Vec2
  - or Mat2, Mat2
  - or Mat3, Int
  - or Mat3, BigInt
  - or Mat3, Real
  - or Mat3, Vec3
  - or Mat3, Mat3
  - or Mat4, Int
  - or Mat4, BigInt
  - or Mat4, Real
  - or Mat4, Vec4
  - or Mat4, Mat4
  - [Go Back](#div)

#### Exp

  - Int
  - or BigInt
  - or Real
  - [Go Back](#exp)

#### Fact

  - Int
  - [Go Back](#fact)

#### Floor

  - Real
  - [Go Back](#floor)

#### Frac

  - Real
  - [Go Back](#frac)

#### Gamma

  - Int
  - or BigInt
  - or Real
  - [Go Back](#gamma)

#### Ln

  - Int
  - or BigInt
  - or Real
  - [Go Back](#ln)

#### Log

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - [Go Back](#log)

#### Mat2

  - Vec2, Vec2
  - [Go Back](#mat2)

#### Mat3

  - Vec3, Vec3, Vec3
  - [Go Back](#mat3)

#### Mat4

  - Vec4, Vec4, Vec4, Vec4
  - [Go Back](#mat4)

#### Mod

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - [Go Back](#mod)

#### Mul

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or Int, Vec2
  - or Int, Vec3
  - or Int, Vec4
  - or Int, Mat2
  - or Int, Mat3
  - or Int, Mat4
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or BigInt, Vec2
  - or BigInt, Vec3
  - or BigInt, Vec4
  - or BigInt, Mat2
  - or BigInt, Mat3
  - or BigInt, Mat4
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - or Real, Vec2
  - or Real, Vec3
  - or Real, Vec4
  - or Real, Mat2
  - or Real, Mat3
  - or Real, Mat4
  - or Vec2, Int
  - or Vec2, BigInt
  - or Vec2, Real
  - or Vec2, Mat2
  - or Vec3, Int
  - or Vec3, BigInt
  - or Vec3, Real
  - or Vec3, Mat3
  - or Vec4, Int
  - or Vec4, BigInt
  - or Vec4, Real
  - or Vec4, Mat4
  - or Mat2, Int
  - or Mat2, BigInt
  - or Mat2, Real
  - or Mat2, Vec2
  - or Mat2, Mat2
  - or Mat3, Int
  - or Mat3, BigInt
  - or Mat3, Real
  - or Mat3, Vec3
  - or Mat3, Mat3
  - or Mat4, Int
  - or Mat4, BigInt
  - or Mat4, Real
  - or Mat4, Vec4
  - or Mat4, Mat4
  - [Go Back](#mul)

#### Neg

  - Int
  - or BigInt
  - or Real
  - or Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#neg)

#### Pow

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - [Go Back](#pow)

#### Quot

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - [Go Back](#quot)

#### Round

  - Real
  - [Go Back](#round)

#### Sign

  - Int
  - or BigInt
  - or Real
  - [Go Back](#sign)

#### Sqr

  - Int
  - or BigInt
  - or Real
  - [Go Back](#sqr)

#### Sqrt

  - Int
  - or BigInt
  - or Real
  - [Go Back](#sqrt)

#### Sub

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - or Vec2, Vec2
  - or Vec3, Vec3
  - or Vec4, Vec4
  - or Mat2, Mat2
  - or Mat3, Mat3
  - or Mat4, Mat4
  - [Go Back](#sub)

#### Trunc

  - Real
  - [Go Back](#trunc)

#### Vec2

  - Int, Int
  - or Int, BigInt
  - or Int, Real
  - or BigInt, Int
  - or BigInt, BigInt
  - or BigInt, Real
  - or Real, Int
  - or Real, BigInt
  - or Real, Real
  - [Go Back](#vec2)

#### Vec3

  - Int, Int, Int
  - or Int, Int, BigInt
  - or Int, Int, Real
  - or Int, BigInt, Int
  - or Int, BigInt, BigInt
  - or Int, BigInt, Real
  - or Int, Real, Int
  - or Int, Real, BigInt
  - or Int, Real, Real
  - or BigInt, Int, Int
  - or BigInt, Int, BigInt
  - or BigInt, Int, Real
  - or BigInt, BigInt, Int
  - or BigInt, BigInt, BigInt
  - or BigInt, BigInt, Real
  - or BigInt, Real, Int
  - or BigInt, Real, BigInt
  - or BigInt, Real, Real
  - or Real, Int, Int
  - or Real, Int, BigInt
  - or Real, Int, Real
  - or Real, BigInt, Int
  - or Real, BigInt, BigInt
  - or Real, BigInt, Real
  - or Real, Real, Int
  - or Real, Real, BigInt
  - or Real, Real, Real
  - [Go Back](#vec3)

#### Vec4

  - Int, Int, Int, Int
  - or Int, Int, Int, BigInt
  - or Int, Int, Int, Real
  - or Int, Int, BigInt, Int
  - or Int, Int, BigInt, BigInt
  - or Int, Int, BigInt, Real
  - or Int, Int, Real, Int
  - or Int, Int, Real, BigInt
  - or Int, Int, Real, Real
  - or Int, BigInt, Int, Int
  - or Int, BigInt, Int, BigInt
  - or Int, BigInt, Int, Real
  - or Int, BigInt, BigInt, Int
  - or Int, BigInt, BigInt, BigInt
  - or Int, BigInt, BigInt, Real
  - or Int, BigInt, Real, Int
  - or Int, BigInt, Real, BigInt
  - or Int, BigInt, Real, Real
  - or Int, Real, Int, Int
  - or Int, Real, Int, BigInt
  - or Int, Real, Int, Real
  - or Int, Real, BigInt, Int
  - or Int, Real, BigInt, BigInt
  - or Int, Real, BigInt, Real
  - or Int, Real, Real, Int
  - or Int, Real, Real, BigInt
  - or Int, Real, Real, Real
  - or BigInt, Int, Int, Int
  - or BigInt, Int, Int, BigInt
  - or BigInt, Int, Int, Real
  - or BigInt, Int, BigInt, Int
  - or BigInt, Int, BigInt, BigInt
  - or BigInt, Int, BigInt, Real
  - or BigInt, Int, Real, Int
  - or BigInt, Int, Real, BigInt
  - or BigInt, Int, Real, Real
  - or BigInt, BigInt, Int, Int
  - or BigInt, BigInt, Int, BigInt
  - or BigInt, BigInt, Int, Real
  - or BigInt, BigInt, BigInt, Int
  - or BigInt, BigInt, BigInt, BigInt
  - or BigInt, BigInt, BigInt, Real
  - or BigInt, BigInt, Real, Int
  - or BigInt, BigInt, Real, BigInt
  - or BigInt, BigInt, Real, Real
  - or BigInt, Real, Int, Int
  - or BigInt, Real, Int, BigInt
  - or BigInt, Real, Int, Real
  - or BigInt, Real, BigInt, Int
  - or BigInt, Real, BigInt, BigInt
  - or BigInt, Real, BigInt, Real
  - or BigInt, Real, Real, Int
  - or BigInt, Real, Real, BigInt
  - or BigInt, Real, Real, Real
  - or Real, Int, Int, Int
  - or Real, Int, Int, BigInt
  - or Real, Int, Int, Real
  - or Real, Int, BigInt, Int
  - or Real, Int, BigInt, BigInt
  - or Real, Int, BigInt, Real
  - or Real, Int, Real, Int
  - or Real, Int, Real, BigInt
  - or Real, Int, Real, Real
  - or Real, BigInt, Int, Int
  - or Real, BigInt, Int, BigInt
  - or Real, BigInt, Int, Real
  - or Real, BigInt, BigInt, Int
  - or Real, BigInt, BigInt, BigInt
  - or Real, BigInt, BigInt, Real
  - or Real, BigInt, Real, Int
  - or Real, BigInt, Real, BigInt
  - or Real, BigInt, Real, Real
  - or Real, Real, Int, Int
  - or Real, Real, Int, BigInt
  - or Real, Real, Int, Real
  - or Real, Real, BigInt, Int
  - or Real, Real, BigInt, BigInt
  - or Real, Real, BigInt, Real
  - or Real, Real, Real, Int
  - or Real, Real, Real, BigInt
  - or Real, Real, Real, Real
  - [Go Back](#vec4)

#### And

  - Int, Int
  - [Go Back](#and)

#### Not

  - Int
  - [Go Back](#not)

#### Or

  - Int, Int
  - [Go Back](#or)

#### Sll

  - Int, Int
  - [Go Back](#sll)

#### Srl

  - Int, Int
  - [Go Back](#srl)

#### Xor

  - Int, Int
  - [Go Back](#xor)

#### Bin

  - Int
  - [Go Back](#bin)

#### Dec

  - Int
  - [Go Back](#dec)

#### Hex

  - Int
  - or Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#hex)

#### Oct

  - Int
  - [Go Back](#oct)

#### Col

  - Mat2, Int
  - or Mat3, Int
  - or Mat4, Int
  - [Go Back](#col)

#### Det

  - Mat2
  - or Mat3
  - or Mat4
  - [Go Back](#det)

#### IMat

  - Int
  - [Go Back](#imat)

#### Inv

  - Mat2
  - or Mat3
  - or Mat4
  - [Go Back](#inv)

#### Resize

  - Mat2, Int
  - or Mat3, Int
  - or Mat4, Int
  - [Go Back](#resize)

#### Rotmat

  - Int
  - or BigInt
  - or Real
  - or Vec3
  - [Go Back](#rotmat)

#### Row

  - Mat2, Int
  - or Mat3, Int
  - or Mat4, Int
  - [Go Back](#row)

#### Scalemat

  - Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#scalemat)

#### TPose

  - Mat2
  - or Mat3
  - or Mat4
  - [Go Back](#tpose)

#### Transmat

  - Vec2
  - or Vec3
  - [Go Back](#transmat)

#### Range

  - Int
  - [Go Back](#range)

#### Avg

  - Int
  - [Go Back](#avg)

#### Max

  - Int
  - [Go Back](#max)

#### Median

  - Int
  - [Go Back](#median)

#### Min

  - Int
  - [Go Back](#min)

#### NormDist

  - Int
  - [Go Back](#normdist)

#### NPV

  - Int, Int
  - or BigInt, Int
  - or Real, Int
  - [Go Back](#npv)

#### SampNormDist

  - Int
  - [Go Back](#sampnormdist)

#### SampStdDev

  - Int
  - [Go Back](#sampstddev)

#### StdDev

  - Int
  - [Go Back](#stddev)

#### Sum

  - Int
  - [Go Back](#sum)

#### Acos

  - Int
  - or BigInt
  - or Real
  - [Go Back](#acos)

#### Acosh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#acosh)

#### Asin

  - Int
  - or BigInt
  - or Real
  - [Go Back](#asin)

#### Asinh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#asinh)

#### Atan

  - Int
  - or BigInt
  - or Real
  - [Go Back](#atan)

#### Atanh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#atanh)

#### Cos

  - Int
  - or BigInt
  - or Real
  - [Go Back](#cos)

#### Cosh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#cosh)

#### Sin

  - Int
  - or BigInt
  - or Real
  - [Go Back](#sin)

#### Sinh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#sinh)

#### Tan

  - Int
  - or BigInt
  - or Real
  - [Go Back](#tan)

#### Tanh

  - Int
  - or BigInt
  - or Real
  - [Go Back](#tanh)

#### Cross

  - Vec3, Vec3
  - [Go Back](#cross)

#### Dot

  - Vec2, Vec2
  - or Vec3, Vec3
  - or Vec4, Vec4
  - [Go Back](#dot)

#### Len

  - Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#len)

#### Lensqr

  - Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#lensqr)

#### Norm

  - Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#norm)

#### Rev

  - Vec2
  - or Vec3
  - or Vec4
  - [Go Back](#rev)

## Examples

#### Abs

- Example 1
  - Parameter
    - 3
  - Output
    - 3
- Example 2
  - Parameter
    - -5
  - Output
    - 5

[Go Back](#abs)

#### Add

- Example 1
  - Parameters
    - 3
    - 5
  - Output
    - 8
- Example 2
  - Parameters
    - [1, 2]
    - [3, 4]
  - Output
    - [4, 6]

[Go Back](#add)

#### Cbrt

- Example 1
  - Parameter
    - 85
  - Output
    - 4.397

[Go Back](#cbrt)

#### Ceil

- Example 1
  - Parameter
    - 3.5
  - Output
    - 4
- Example 2
  - Parameter
    - -3.5
  - Output
    - -3

[Go Back](#ceil)

#### Concat

- Example 1
  - Parameters
    - 1
    - 2
  - Output
    - [1, 2]
- Example 2
  - Parameters
    - [1, 2]
    - 3
  - Output
    - [1, 2, 3]
- Example 3
  - Parameters
    - 3
    - [1, 2]
  - Output
    - [3, 1, 2]
- Example 4
  - Parameters
    - [1, 2, 3]
    - 4
  - Output
    - [1, 2, 3, 4]
- Example 5
  - Parameters
    - 4
    - [1, 2, 3]
  - Output
    - [4, 1, 2, 3]
- Example 6
  - Parameters
    - [1, 2]
    - [3, 4]
  - Output
    - [1, 2, 3, 4]

[Go Back](#concat)

#### Convert

- Example 1
  - Parameters
    - 78
    - _f
    - _c
  - Output
    - 25.56
- Example 2
  - Parameters
    - 68
    - _mi
    - _km
  - Output
    - 109.4
- Example 3
  - Parameters
    - 8
    - _tbsp
    - _cup
  - Output
    - 0.5
- Example 4
  - Parameters
    - [140, 217, 217]
    - _rgb
    - _oklch
  - Output
    - [0.8355, 0.076, 195.8]

[Go Back](#convert)

#### Cube

- Example 1
  - Parameter
    - 3
  - Output
    - 27

[Go Back](#cube)

#### Div

- Example 1
  - Parameters
    - 3
    - 5
  - Output
    - 0.6
- Example 2
  - Parameters
    - [1, 2]
    - 3
  - Output
    - [0.3333, 0.6667]

[Go Back](#div)

#### Exp

- Example 1
  - Parameter
    - 3
  - Output
    - 20.09

[Go Back](#exp)

#### Fact

- Example 1
  - Parameter
    - 3
  - Output
    - 6

[Go Back](#fact)

#### Floor

- Example 1
  - Parameter
    - 3.5
  - Output
    - 3
- Example 2
  - Parameter
    - -3.5
  - Output
    - -4

[Go Back](#floor)

#### Frac

- Example 1
  - Parameter
    - 3.5
  - Output
    - 0.5
- Example 2
  - Parameter
    - -3.5
  - Output
    - -0.5

[Go Back](#frac)

#### Gamma

- Example 1
  - Parameter
    - 3.5
  - Output
    - 3.323
- Example 2
  - Parameter
    - -3.5
  - Output
    - 0.2701

[Go Back](#gamma)

#### Ln

- Example 1
  - Parameter
    - 35
  - Output
    - 3.555

[Go Back](#ln)

#### Log

- Example 1
  - Parameters
    - 2
    - 16
  - Output
    - 4

[Go Back](#log)

#### Mat2

- Example 1
  - Parameters
    - [1, 2]
    - [3, 4]
  - Output
    - {[1, 2], [3, 4]}

[Go Back](#mat2)

#### Mat3

- Example 1
  - Parameters
    - [1, 2, 3]
    - [4, 5, 6]
    - [7, 8, 9]
  - Output
    - {[1, 2, 3], [4, 5, 6], [7, 8, 9]}

[Go Back](#mat3)

#### Mat4

- Example 1
  - Parameters
    - [1, 2, 3, 4]
    - [5, 6, 7, 8]
    - [9, 10, 11, 12]
    - [13, 14, 15, 16]
  - Output
    - {[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12], [13, 14, 15, 16]}

[Go Back](#mat4)

#### Mod

- Example 1
  - Parameters
    - 5
    - 3
  - Output
    - 2

[Go Back](#mod)

#### Mul

- Example 1
  - Parameters
    - 3
    - 5
  - Output
    - 15
- Example 2
  - Parameters
    - {[1, 2], [3, 4]}
    - [5, 6]
  - Output
    - [17, 39]
- Example 3
  - Parameters
    - [1, 2]
    - 3
  - Output
    - [3, 6]

[Go Back](#mul)

#### Neg

- Example 1
  - Parameter
    - 3
  - Output
    - -3
- Example 2
  - Parameter
    - -5
  - Output
    - 5
- Example 3
  - Parameter
    - [1, 2, 3]
  - Output
    - [-1, -2, -3]

[Go Back](#neg)

#### Pow

- Example 1
  - Parameters
    - 3
    - 5
  - Output
    - 243
- Example 2
  - Parameters
    - 25
    - 0.5
  - Output
    - 5

[Go Back](#pow)

#### Quot

- Example 1
  - Parameters
    - 5
    - 3
  - Output
    - 1

[Go Back](#quot)

#### Round

- Example 1
  - Parameter
    - 3.5
  - Output
    - 4
- Example 2
  - Parameter
    - -3.5
  - Output
    - -4

[Go Back](#round)

#### Sign

- Example 1
  - Parameter
    - 3.5
  - Output
    - 1
- Example 2
  - Parameter
    - 0
  - Output
    - 0
- Example 3
  - Parameter
    - -3.5
  - Output
    - -1

[Go Back](#sign)

#### Sqr

- Example 1
  - Parameter
    - 3
  - Output
    - 9

[Go Back](#sqr)

#### Sqrt

- Example 1
  - Parameter
    - 35
  - Output
    - 5.916

[Go Back](#sqrt)

#### Sub

- Example 1
  - Parameters
    - 3
    - 5
  - Output
    - -2
- Example 2
  - Parameters
    - [8, 6]
    - [4, 2]
  - Output
    - [4, 4]

[Go Back](#sub)

#### Trunc

- Example 1
  - Parameter
    - 3.5
  - Output
    - 3
- Example 2
  - Parameter
    - -3.5
  - Output
    - -3

[Go Back](#trunc)

#### Vec2

- Example 1
  - Parameters
    - 1
    - 2
  - Output
    - [1, 2]

[Go Back](#vec2)

#### Vec3

- Example 1
  - Parameters
    - 1
    - 2
    - 3
  - Output
    - [1, 2, 3]

[Go Back](#vec3)

#### Vec4

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 4
  - Output
    - [1, 2, 3, 4]

[Go Back](#vec4)

#### And

- Example 1
  - Parameters
    - 0b1010
    - 0b0110
  - Output
    - 0b10

[Go Back](#and)

#### Not

- Example 1
  - Parameter
    - 0b1010
  - Output
    - 0b101

[Go Back](#not)

#### Or

- Example 1
  - Parameters
    - 0b1010
    - 0b0110
  - Output
    - 0b1110

[Go Back](#or)

#### Sll

- Example 1
  - Parameters
    - 0b1010
    - 2
  - Output
    - 0b101000

[Go Back](#sll)

#### Srl

- Example 1
  - Parameters
    - 0b1010
    - 2
  - Output
    - 0b10

[Go Back](#srl)

#### Xor

- Example 1
  - Parameters
    - 0b1010
    - 0b0110
  - Output
    - 0b1100

[Go Back](#xor)

#### Bin

- Example 1
  - Parameter
    - 42
  - Output
    - 0b101010

[Go Back](#bin)

#### Dec

- Example 1
  - Parameter
    - 0b101010
  - Output
    - 42

[Go Back](#dec)

#### Hex

- Example 1
  - Parameter
    - 42
  - Output
    - 0x2a

[Go Back](#hex)

#### Oct

- Example 1
  - Parameter
    - 42
  - Output
    - 0o52

[Go Back](#oct)

#### Col

- Example 1
  - Parameters
    - {[1, 2], [3, 4]}
    - 0
  - Output
    - [1, 3]

[Go Back](#col)

#### Det

- Example 1
  - Parameter
    - {[1, 2], [3, 4]}
  - Output
    - -2

[Go Back](#det)

#### IMat

- Example 1
  - Parameter
    - 2
  - Output
    - {[1, 0], [0, 1]}

[Go Back](#imat)

#### Inv

- Example 1
  - Parameter
    - {[1, 2], [3, 4]}
  - Output
    - {[-2, 1], [1.5, -0.5]}

[Go Back](#inv)

#### Resize

- Example 1
  - Parameters
    - {[1, 2], [3, 4]}
    - 3
  - Output
    - {[1, 2, 0], [3, 4, 0], [0, 0, 1]}
- Example 2
  - Parameters
    - {[1, 2, 3], [4, 5, 6], [7, 8, 9]}
    - 2
  - Output
    - {[1, 2], [4, 5]}

[Go Back](#resize)

#### Rotmat

- Example 1
  - Parameter
    - 0.785398
  - Output
    - {[0.7071, -0.7071], [0.7071, 0.7071]}
- Example 2
  - Parameter
    - [0.785398, 0, 2.35619]
  - Output
    - {[-0.7071, -0.5, 0.5], [0.7071, -0.5, 0.5], [-0, 0.7071, 0.7071]}

[Go Back](#rotmat)

#### Row

- Example 1
  - Parameters
    - {[1, 2], [3, 4]}
    - 0
  - Output
    - [1, 2]

[Go Back](#row)

#### Scalemat

- Example 1
  - Parameter
    - [3, 5]
  - Output
    - {[3, 0], [0, 5]}

[Go Back](#scalemat)

#### TPose

- Example 1
  - Parameter
    - {[1, 2], [3, 4]}
  - Output
    - {[1, 3], [2, 4]}

[Go Back](#tpose)

#### Transmat

- Example 1
  - Parameter
    - [3, 5]
  - Output
    - {[1, 0, 3], [0, 1, 5], [0, 0, 1]}

[Go Back](#transmat)

#### Range

- Example 1
  - Parameter
    - 3
  - Outputs
    - 0
    - 1
    - 2
    - 3
- Example 2
  - Parameter
    - 5
  - Outputs
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5

[Go Back](#range)

#### Avg

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 2

[Go Back](#avg)

#### Max

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 3

[Go Back](#max)

#### Median

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 2

[Go Back](#median)

#### Min

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 1

[Go Back](#min)

#### NormDist

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - [2, 0.8165]

[Go Back](#normdist)

#### NPV

- Example 1
  - Parameters
    - -20000
    - 12000
    - 14000
    - 16000
    - 0.1
    - 4
  - Output
    - 1.45e+04

[Go Back](#npv)

#### SampNormDist

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - [2, 1]

[Go Back](#sampnormdist)

#### SampStdDev

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 1

[Go Back](#sampstddev)

#### StdDev

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 0.8165

[Go Back](#stddev)

#### Sum

- Example 1
  - Parameters
    - 1
    - 2
    - 3
    - 3
  - Output
    - 6

[Go Back](#sum)

#### Acos

- Example 1
  - Parameter
    - 0.707107
  - Output
    - 0.7854

[Go Back](#acos)

#### Acosh

- Example 1
  - Parameter
    - 1.32461
  - Output
    - 0.7854

[Go Back](#acosh)

#### Asin

- Example 1
  - Parameter
    - 0.707107
  - Output
    - 0.7854

[Go Back](#asin)

#### Asinh

- Example 1
  - Parameter
    - 0.868671
  - Output
    - 0.7854

[Go Back](#asinh)

#### Atan

- Example 1
  - Parameter
    - 1
  - Output
    - 0.7854

[Go Back](#atan)

#### Atanh

- Example 1
  - Parameter
    - 0.655794
  - Output
    - 0.7854

[Go Back](#atanh)

#### Cos

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 0.7071

[Go Back](#cos)

#### Cosh

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 1.325

[Go Back](#cosh)

#### Sin

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 0.7071

[Go Back](#sin)

#### Sinh

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 0.8687

[Go Back](#sinh)

#### Tan

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 1

[Go Back](#tan)

#### Tanh

- Example 1
  - Parameter
    - 0.785398
  - Output
    - 0.6558

[Go Back](#tanh)

#### Cross

- Example 1
  - Parameters
    - [1, 2, 0]
    - [2, 0, 1]
  - Output
    - [2, -1, -4]

[Go Back](#cross)

#### Dot

- Example 1
  - Parameters
    - [1, 2]
    - [2, 1]
  - Output
    - 4

[Go Back](#dot)

#### Len

- Example 1
  - Parameter
    - [1, 2]
  - Output
    - 2.236

[Go Back](#len)

#### Lensqr

- Example 1
  - Parameter
    - [1, 2]
  - Output
    - 5

[Go Back](#lensqr)

#### Norm

- Example 1
  - Parameter
    - [1, 2]
  - Output
    - [0.4472, 0.8944]

[Go Back](#norm)

#### Rev

- Example 1
  - Parameter
    - [1, 2]
  - Output
    - [2, 1]

[Go Back](#rev)
