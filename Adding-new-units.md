# Adding new units

[Jump to the quick reference guide](#quick-reference-guide)

RCalc supports converting between units within the same logical *unit family*. Each unit family has a *base type* that the unit operates on (such as `Real` for temperature, `Vec4` for colors with an alpha component, etc...), and a *base unit* that is the central point around which every other unit in the family is defined against.

Each unit (including the base unit) is defined with a human readable name used for the built-in help text and for input display on the stack, and a *usage* which specifies how to invoke the unit in the scratchpad. Each non-base unit is also defined with two functions: one to convert *from* the base unit, and one to convert *to* the base unit.

With these two functions, any unit can be converted to any other unit in the family with the following sequence:

`<source_unit> => <base_unit> => <target_unit>`

To demonstrate how to add new units and unit families, here is the entire implementation of the `Temperature` unit family:

## Temperature example

```c++
/* core/units/temperature.inc */

UNIT_FAMILY(Temperature, Real, Celsius, c);


UNIT_FROM_BASE(Temperature, Real, Fahrenheit, f) {
    return Ok((9.0 / 5.0) * (value - 273.15) + 32.0);
}

UNIT_TO_BASE(Temperature, Real, Fahrenheit, f) {
    return Ok((5.0 / 9.0) * (value - 32.0) + 273.15);
}


UNIT_FROM_BASE(Temperature, Real, Kelvin, k) {
    return Ok(value + 273.15);
}

UNIT_TO_BASE(Temperature, Real, Kelvin, k) {
    return Ok(value - 273.15);
}

```

Here I've placed the definition of the 'Temperature' family in a file called `temperature.inc`, under the `core/units` directory. At build time, SCons will look for unit/family implementations in files in this directory with the `.inc` extension.

> [!IMPORTANT]  
> Notice how there are no `#include` statements at the top of this file.
> As the `.inc` extension might give away, these files are not compiled directly, but are instead included in the much larger `core/units/units.gen.cpp`.
> Everything in the `.inc` files will end up inside the `RCalc::Units` namespace. As such, any files `#include`d here will almost certainly cause problems. Please see [here](#requires) for details on to request top-level `#include`s from the build system.

Lets break down this example line by line.

`UNIT_FAMILY(Temperature, Real, Celsius, c);` declares a unit family named `Temperature`, which operates on `Real` values. The family's base unit is named `Celsius`, and it's usage is `c` (meaning to use the unit, you enter `_c` in the scratchpad). Note that the usage specified here does *not* include the leading underscore.

`UNIT_FROM_BASE(Temperature, Real, Fahrenheit, f)` defines how to convert from the Temperature base unit (`Celsius`) to a new unit named `Fahrenheit` (who's usage is `f`). This macro evaluates to a function definition that takes in a `Real` value, and returns a `Result<Real>`. If we wanted to return an error (for example, a given color being out of range of its colorspace), we would return the `Err` variant.

`UNIT_TO_BASE(Temperature, Real, Fahrenheit, f)` defines how to convert from the `Fahrenheit` unit *into* our base unit (`Kelvin`). Like `UNIT_FROM_BASE`, this evaluates to a function definition that takes in a `Real` value, and returns a `Result<Real>`.

The next `UNIT_FROM_BASE` and `UNIT_TO_BASE` similarly define how to convert between `Celsius` and `Kelvin`.

## 2D Coordinate Example

Let's take a look at another example, the conversion between 2D Coordinates (Cartesian XY <=> Polar)

```c++
/* core/units/coord2d.inc */

UNIT_FAMILY(Coord2D, Vec2, "Cartesian [X, Y]", cartxy);

// @RCalcUnit
// Requires: <glm/geometric.hpp>
// Requires: <cmath>
UNIT_FROM_BASE(Coord2D, Vec2, "Polar [r, θ]", polar) {
    Real r = glm::length(value);

    if (r == 0) {
        return Ok(Vec2(0.0, 0.0));
    }
    
    Real theta = std::atan2(value.y, value.x);
    return Ok(Vec2(r, theta));
}

// @RCalcUnit
// Requires: <cmath>
UNIT_TO_BASE(Coord2D, Vec2, "Polar [r, θ]", polar) {
    Real x = value.x * std::cos(value.y);
    Real y = value.x * std::sin(value.y);
    return Ok(Vec2(x, y));
}
```

Let's break down what's new in this example:

`// @RCalcUnit` announces the start of a metadata block. The block comprises comments describing a unit, and ends with the unit declaration of the unit being described.

`// Requires: <glm/geometric.hpp>` tells the unit system that, in order to convert from the base unit into polar coordinates, we need the GLM Geometric header (to get access to `glm::length`).

Note that the temperature from/to base functions did not have metadata blocks. If there is no metadata to attach to a function / unit, then the metadata block is not required. However, the temperature *family declaration* did have a metadata block. In this case, the tags apply to the implicit from/to functions for the base unit.

Now that we're familiar with metadata blocks, let's discuss one final aspect.

## Sort Order

Unlike operators (and their categories) and commands, sorting the names of units within families alphabetically can be confusing and unintuitive: `Days, Hours, Julian Years, Microseconds, Milliseconds, Minutes, Nanoseconds, Seconds, Weeks` is objectively the wrong order. Therefore, units within a family are presented in the built-in help text in the same order that they are parsed in (by default).

To reduce the effects of floating point imprecision when converting through the base unit, it can beneficial to make the base unit one that is roughly "in the middle", in terms of magnitude. For example, 1 second is `1e9` seconds, and (roughly) `3e-8` years, so it's a good candidate for being the base unit.

It makes sense to sort units of time by their magnitude (i.e. from `Nanoseconds` to `Julian Years`), so it would be best to put `Seconds` in the middle of the list. As previously discussed, however, the family's base unit is the first unit parsed, and will therefore be the first item in the list.

To resolve this conflict, you can use a metadata block to specify the position in the list for a particular unit, like so:

```c++
/* core/units/time.inc */

// @RCalcUnit
// SortOrder: 3
UNIT_FAMILY(Time, Real, Seconds, s);
```

This metadata block appears before the family declaration, so it applies to the base unit. It specifies that the base unit will have a sort order of `3`, meaning it will appear fourth in the list (sort order is zero-indexed), allowing the `Time` family units to be in increasing order of magnitude.

Sort order should be fairly intuitive, but here are a few quick points about the details:

1. Any unit can have its sort order specified, including the base unit.

2. No specified sort order may be less than zero.

3. If the sort order is specified differently between the from base function and the to base function, whichever is parsed first will be used.

4. No two units in a family may have the same sort order.

5. Units with a specified order will appear in that position, with the remaining units (with no specified order) 'filling in the gaps' in parse order.

6. Units with a sort order larger than the number of units (e.g. `SortOrder: 9999999`) will appear at the end of the list.

## Quick Reference Guide

## Unit Family Declaration

`UNIT_FAMILY(<family_name>, <base_type>, <base_unit_name>, <base_unit_usage>);`
  - Must be parsed before any of the family's units.

## Unit Declaration(s)

`UNIT_FROM_BASE(<family_name>, <base_type>, <unit_name>, <unit_usage>)`
  - Parameter: `<base_type> value`
  - Expected return value: `Result<<base_type>>`
  - This function takes a value in the base unit, and returns a value in the new unit.

`UNIT_TO_BASE(<family_name>, <base_type>, <unit_name>, <unit_usage>)`
  - Parameter: `<base_type> value`
  - Expected return value: `Result<<base_type>>`
  - This function takes a value in the new unit, and returns a value in the base unit.

### Metadata Block

```
// @RCalcUnit
// Requires: "required/header_1.h"
// Requires: <required/header2.h>
// SortOrder: 3
```

#### Requires
  - Path to be `#include`d at the top level of the generated file.
  - Optional.
  - If one unit `Requires` a file, its contents will be available to every unit.
  - Should be provided one time per file to `#include`.

#### Sort Order
  - Specifies the position within the list of the family's units that this unit should appear.
  - See [here](#sort-order) for more information.