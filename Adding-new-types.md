# Adding new types

RCalc currently supports ten different types (Int, BigInt, Real, Vec2, Vec3, Vec4, Mat2, Mat3, Mat4, and Unit), and with some work it could accept even more.

The type system inside RCalc is complex and far-reaching. This document is not intended to be a step-by-step guide to adding a new type to RCalc. Rather, it is a list of all the places you will need to update during the process of implementing a new type.

## `core/types.h`

1. Please put your new type behind a typedef and only reference it using the typedef to allow for potentially swapping it out later.

2. Add a new enum case to the Type enum at the end of the list, but before `MAX_TYPE`. Please follow the existing naming convention (i.e. `TYPE_NEWUNIT`).

## `core/types.cpp`

1. *In the unlikely occasion that your new type is castable by the build system*, update the logic in the `is_type_castable` function in `core/types.cpp`, which is used by the autocomplete system to suggest appropriate units for conversion.

## `core/value.h`

1. Add a conversion operator declaration (i.e. `operator NewUnit() const;`)

2. Add a Value constructor declaration (i.e. `Value(NewUnit value, Representation repr = REPR_NONE);`)

## `core/value.cpp`

1. Define a value pool (i.e. `DEFINE_POOL(NewUnit);`)

2. Add the user-facing name of the unit to the const char* array `type_names`

3. Define a value pool conversion (i.e. `POOL_CONVERT(NewUnit, TYPE_NEWUNIT);`)

4. Define a value pool constructor (i.e. `POOL_CONSTRUCT(NewUnit, TYPE_NEWUNIT);`)

5. Extend the destructor to free using value pool (i.e. `POOL_FREE(NewUnit, TYPE_NEWUNIT);`)

6. Extend `std::optional<Value> Value::parse(const std::string& str)` to parse the new value type from user input

7. Extend `std::string Value::to_string(DisplayableTag tags)` to format the new value type for display according to the given tags

8. Extend `void Value::ref()` to use the new value pool (i.e. `POOL_REF(NewUnit, TYPE_NEWUNIT)`)

9. Extend `void Value::unref()` to use the new value pool (i.e. `POOL_UNREF(NewUnit, TYPE_NEWUNIT)`)

10. Extend `bool Value::operator==(const Value& other) const` to use *either* the new value pool (i.e. `POOL_COMPARE(NewUnit, TYPE_NEWUNIT)`), or manually implement comparison if needed.

## `app/operators/operators_builders.py`

1. Add the name of your new type, and the next consecutive number, to the Types dictionary

## `core/units/units_builders.py`

1. *If it makes sense for your type to be the base type for a unit family*, add the name of your new type, and the next consecutive number, to the Types dictionary
