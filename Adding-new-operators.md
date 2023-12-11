# Adding new operators

[Jump to the quick reference guide](#quick-reference-guide)

RCalc's operator system is incredibly flexible, and makes it easy
to implement operators that can accept any of its ten different types
and manipulate the stack, while greatly assisting with the burden of
type checking and error handling. To accomplish this, operators are
implemented in a light DSL-like wrapper around C++. Then, the python buildsystem parses these operator definitions and generates the >10,000 lines of C++ glue code needed to bring the system to life.

Operators in RCalc are functions that take "concrete types" as parameters, and return `Value` types as results. RCalc supports ten different concrete types: Int, BigInt, Real, Vec2, Vec3, Vec4, Mat2, Mat3, Mat4, and Unit; meanwhile `Value` is the core type contained inside the RPN Stack which wraps the concrete type and is the expected return type for all of our operators.

To demonstrate, here is a simple operator that simply halves the given value:

## Half Operator Example

```c++
/* app/operators/half.inc */

// @RCalcOperator
// Description: Halves the given value.
RCALC_OP_1(Half, Int, arg0) {
    return Ok(Value(arg0 / 2.0));
}

RCALC_FMT_1(Half, arg0) {
    return create_displayables_from("half(", arg0.p_input, ")");
}
```

Here I've placed the definition for our 'Half' operator in a file called `half.inc`, under the `app/operators` directory. At build time, SCons will look for operator implementations in files in this directory with the `.inc` extension.

> [!IMPORTANT]  
> Notice how there are no `#include` statements at the top of this file.
> As the `.inc` extension might give away, these files are not compiled directly, but are instead included in the much larger `app/operators/operators.gen.cpp`.
> Everything in the `.inc` files will end up inside the `RCalc::Operators` namespace. As such, any files `#include`d here will almost certainly cause problems. Please see [here](#requires) for details on to request top-level `#include`s from the build system.

Let's break down this example line by line.

`// @RCalcOperator` announces the start of a metadata block. The block comprises comments describing an operator, and ends with the operator declaration of the operator being described.

`// Description: Halves the given value.` gives a description to our operator, which will appear on the built-in help page. Every operator is required to have a description, and not including one is a build-time error.

`RCALC_OP_1` , the operator declaration, is a macro which expands into a function definition. Here the '1' at the end specifies the number of parameters this operator will take. (This can be anywhere between 0 and 10).

`Half` is the name of our new operator.

`Int` is the type of our first parameter.

`arg0` is the name of our first parameter into the function.

> [!NOTE]  
> When evaluated at build time, this entire line becomes:
>
> `Result<Value> OP1_Int_Half(Int arg0) {`
>
> Therefore, our implementation of the Half operator is a function that takes one `Int` and returns a `Result<Value>`. The result type here is largely similar to that found in Rust: a tagged enum that can contain an `Ok` (containing a `Value`), or an `Err` (containing a `std::string`).

`return Ok(Value(arg0 / 2.0));` is the actual meat of our implementation. First we create a new `Value` with our given parameter divided by 2, then we wrap it in the `Ok` variant of `Result<>`.

> [!NOTE]  
> If this implementation wanted to report an error to the user instead, we would return the `Err` variant, which contains a reason and a message. For example, `return Err(ERR_INVALID_PARAM, "Half won't operate on unlucky numbers!");`

`RCALC_FMT_1(Half, arg0)` is an operator format declaration. Much like the operator declaration, the '1' specifies the number of parameters, `Half` is the name of the operator, and `arg0` is the name of our first parameter.

> [!NOTE]  
> Each operator is required to define a format function that uses the given input(s) to compose a representation of the operation. For example, the factorial of five is represented in RCalc as `5!` (the formatted input) on the left side of the screen, and `120` (the answer) on the right side. This function is what is defined with the operator format declaration, which is a macro. In this example, it evaluates to:
>
> `std::shared_ptr<RCalc::Displayable> OP_FormatInput_Half(const StackItem& arg0)`
>
> Here, we are returning a shared pointer of an `RCalc::Displayable`, a recursive linked list data structure that describes how to display values and the operations done to them. Additionally, instead of receiving concrete types, like `Int`, our parameters are `StackItem`s. This gives us access to the `Displayable`s of our parameters, which we can use to compose our result.

`return create_displayables_from("half(", arg0.p_input, ")");` handles the creation of our `Displayable` linked list. We can call `create_displayables_from` with any combination of const string literals, std::strings, `Values` (though we won't do this often here), and other `Displayable`s.

> [!NOTE]  
> Notice how our second argument to `create_displayables_from` is `arg0.p_input`, the `Displayable` list of our parameter. This is acceptable since we wrap our input in const char parenthesis, however other operators like *Fact* do not take this approach.
> 
> In order to ensure that the factorial of `2 + 3` is rendered as `(2 + 3)!` instead of `2 + 3!` (a very different meaning), *Fact*'s format function looks like this: `create_displayables_from(arg.get_input_formatted(), "!")`.
>
> `get_input_formatted()` is a function of `Displayable` that wraps expressions in parenthesis automatically, but passes through non-expressions as is. This way, the factorial of 5 is `5!`, and the factorial of `2 + 3` is `(2 + 3)!`.
>
> This function is *not* used when we use our own parenthesis, as in the Half example, to avoid having two sets of parenthesis (i.e. `half((2 + 3))`).
>
> Finally, observe that the factorial of `half(5)` is `(half(5))!`. Clearly, RCalc believes the result of `Half` is an expression and needs parenthesis, but in my opinion, it would look better as `half(5)!`. For more information about this, see [the 'noexpr' tag](#no_expr).

## Multiple parameters

Let's take a look at another example. This time, let's add a fun easter egg by extending the `Mul` operator, so that when you multiply a Vec2 by an Int, you get an aged reference.

```c++
RCALC_OP_2(Mul, Vec2, Int, arg0, arg1) {
    return Ok(Value((Int)42));
}
```

aaaaand that's it. We don't need a metadata block as we have no metadata to add, and we don't need a format function as `Mul` already has one. What we *do* have is two big takeaways:

1. When we have multiple parameters, in this case two, the order of arguments to the `RCALC_OP_*` macro are: the name of the operator first, then the types for the parameters, *then* the names of the parameters in the function. Since the same operator can be defined multiple times, only differing by the types of parameters it accepts, putting all the types immediately next to each other makes it easier to tell at a glance which combinations of types have been implemented.

2. We can compile this operator and see that `[1, 2] * 3` equals `42` as expected, but hold on a moment. We were already able to multiply a `Vec2` by an `Int`: without this implementation, `[1, 2] * 3` equals `[3, 6]`. Did we redefine an implementation? Not quite. If you copy and paste our easter egg implementation so that it has two copies, you get a compile time error: `Cannot redefine Mul call with types 'Vec2, Int'`. Because our operaotr (with only one copy) compiles at all, clearly there wasn't any prior definition for how to multiply a `Vec2` by an `Int`, which begs the question: what implementation *was* getting called, and how? We'll discover this together in the next section on *type casting*.

## BigInt/Real Casts

Let's return to our `Half` operator, which has an extremely subtle problem: It doesn't work for the vast majority of numbers. Specifically, it only recognizes `Int`s, with `BigInt`s and `Real`s being unsupported. Let's fix that:

```c++
// @RCalcOperator
// Description: Halves the given value.
RCALC_OP_1(Half, Int, arg0) {
    return Ok(Value(arg0 / 2.0));
}

RCALC_OP_1(Half, BigInt, arg0) {
    return Ok(Value(arg0.get_real<Real>() / 2.0));
}

RCALC_OP_1(Half, Real, arg0) {
    return Ok(Value(arg0 / 2.0));
}
```

...

On second thought, this *sucks*.

I don't want to write the exact same implementation three times in a row, and neither should you. Luckily, we can take advantage of a key insight: because we're dividing by `2.0`, our arg0 always ends up as a `Real`. We can take advantage of that, and *only* define `Half` as taking a `Real`, then we ask the operator system to do the conversion for us. Here's how:

```c++
// @RCalcOperator
// Description: Halves the given value.
// Tags: [real_cast]
RCALC_OP_1(Half, Real, arg0) {
    return Ok(Value(arg0 / 2.0));
}
```

The metadata line `Tags: [real_cast]` is doing a lot of heavy lifting here! `Tags` expected a comma separated list of tags surrounded by square brackets, in this case we just have one: `real_cast`. When the buildsystem sees that, it knows that any `Real` parameters in our implementation should also accept `Int` and `BigInt` parameters cast to a `Real`. Any parameter that is not a `Real` will be left alone.

If we used `real_cast` on an operator that had parameters `Real, Vec3`, the operator system would accept `Int, Vec3` and `BigInt, Vec3` as well.

If we used `real_cast` on an operator that had parameters `Real, Real`, the operator system would accept `Int, Int; Int, BigInt; Int, Real; BigInt, Int; BigInt, BigInt; BigInt, Real; Real, Int; Real, BigInt; and Real, Real`. That's a lot of work we wouldn't have to do!

There's another similar tag, `bigint_cast`, that the buildsystem will recognize too. As you can probably intuit, this will allow any `BigInt` parameters to accept upcasted `Int`s, while leaving all other types alone. For a full list of recognized tags, see [here](#metadata-tag-list).

Finally, it's important to note that `bigint_cast` and `real_cast` are *weak* implementations. If a potential permutation of a `bigint_cast` or `real_cast` is already manually implemented, the permutation will be discarded and the manual implementation will be used. If a potential permutation of a `real_cast` is already generated by another implementation's `bigint_cast`, the `real_cast` permutation will be discarded and the `bigint_cast` permutation will be used.

For example, `Mul(Int, Int)` will define one implementation. Adding `[bigint_cast] Mul(BigInt, BigInt)` will define *three* implementations (`Int, Bigint; BigInt, Int; and BigInt, BigInt`), but will *not* re-define `Int, Int`. Finally, adding `[real_cast] Mul(Real, Real)` will define *five* implementations (`Int, Real; BigInt, Real; Real, Int; Real, BigInt; and Real, Real`), but will *not* re-define any other permutations, as the manual implementations and `bigint_cast` permutations take precidence.

## Reversable operators

Now that we know about *tags* and how they can reduce our workload, let's return to our `Mul` easter egg operator.

We've defined `[1, 2] × 3` to be equal to `42`, but `3 × [1, 2]` still equals `[3, 6]`, and that's against the law! Multiplication is supposed to be commutative, we have to fix this immediately.

We *could* define another implementation of `Mul` that takes types `Int, Vec2`, but that sounds like too much work. Luckily, there's a tag meant just for commutative operators with two parameters: `reversable`.

Let's see what that looks like

```c++
// @RCalcOperator
// Tags: [reversable]
RCALC_OP_2(Mul, Vec2, Int, arg0, arg1) {
    return Ok(Value((Int)42));
}
```

When the build system sees `reversable`, it knows it can swap the parameters around without consequence. An `Int` multiplied with a `Vec2` is silently turned into a `Vec2` multiplied with an `Int`, and our same implementation is called.

With `bigint_cast`, `real_cast`, and `reversable`, we have the ability to reduce the amount of redundant work done in a big way. For a contained example, the implementation for multiplying a `Vec2` with a `Real` is both `real_cast` and `reversable`, generating 6 pairs of accepted types from our single implementation.

> [!IMPORTANT]  
> Reversable operators also factor into `bigint_cast` and `real_cast` precidence. The complete precidence order is:
> 
> 1. Manual implementations
> 2. Reversed manual implementations
> 3. `bigint_cast` permutations
> 4. Reversed `bigint_cast` permutations
> 5. `real_cast` permutations
> 6. Reversed `real_cast` permutations

## Stack Ref

What if you want your operators to do more? To operate on a variable number of parameters? What if you want to pass data from your operators to your format function? Let's look at one final example to explore these questions.

Below is an operator that takes one parameter and counts how many times that parameter appears in the stack, telling you the count and the percentage:

```c++
// @RCalcOperator
// Description: Counts how many times arg0 appeared on the stack.
// Requires: "core/format.h"
RCALC_OP_1_S(HowMany, Int, arg0) {
    Int count = 1; // Include our argument in the count
    Value target = arg0;

    for (const StackItem& item : stack.get_items()) {
        if (item.result == target) {
            count += 1;
        }
    }

    stack.set_message<Int>(count);

    return Ok(Value(count));
}

RCALC_FMT_1_S(HowMany, arg0) {
    Int count = stack.get_message<Int>();
    Real percentage = count * 100.0 / (Real)(stack.size() + 1);
    std::string message = fmt("%.1f%% values were ", percentage);
    return create_displayables_from(message, arg0.get_input_formatted());
}
```

Let's break down what's new line by line:

`RCALC_*_S` are new forms of our operator and format declarations. The `_S` suffix means these functions are given `RPNStack& stack` as a new parameter. The stack, at the moment these functions are called, has already had the values used as parameters removed. Additionally, the format function is called before the resulting value is pushed onto the stack. See `app/stack.h` for more info on what you can do with a stack reference.

`stack.set_message<Int>(count)` allows us to (ab)use the stack to send data, such as our result, from our operator function to the format function. `set_message` is templated on the type of the data, and accepts `emplace` style parameters: constructor arguments or an initializer list. Each call to `set_message<T>` must be paired with one call to `get_message<T>`.

`stack.get_message<Int>()` allows us to retrieve the message set earlier. In debug builds, the type requested is compared with the type stored, and a mismatch will throw an exception. `get_message<T>` returns a value of type `T`, not a pointer or reference type. Additionally, calling `get_message` will clear the stored message, therefore it is an error to call it twice in a row.

By using a stack ref in our operator, we are able to operate on the entire stack regardless of its size. Many of the Statistics Operators, such as *sum*, *min*, *max*, and *avg*, work this way, by using the parameter as a number of items to pop from the stack reference, and using the stack message to send the popped values to the format function.

## Quick Reference Guide

### Operator / Format Declarations

#### <ins>Standard</ins>

`RCALC_OP_<param_count>(<op_name>, <param_types>..., <param_fn_names>...)`
  - Parameters: `<param0_type> <param0_fn_name>, ..., <paramN_type> <paramN_fn_name>`
  - Expected return value: `Result<Value>`

`RCALC_FMT_<param_count>(<op_name>, <param_fn_names>...)`
  - Parameters: `const StackItem& <param0_fn_name>, ... const StackItem& <paramN_fn_name>`
  - Expected return value: `std::shared_ptr<Displayable>`

#### <ins>Stack Ref</ins>

`RCALC_OP_<param_count>_S(<op_name>, <param_types>..., <param_fn_names>...)`
  - Parameters: `RPNStack& stack, <param0_type> <param0_fn_name>, ..., <paramN_fn_type> <paramN_name>`
  - Expected return value: `Result<Value>`

`RCALC_FMT_<param_count>_S(<op_name>, <param_fn_names>...)`
  - Parameters: `RPNStack& stack, const StackItem& <param0_fn_name>, ... const StackItem& <paramN_fn_name>`
  - Expected return value: `std::shared_ptr<Displayable>`

### Metadata Block

```
// @RCalcOperator
// Description: Operator description.
// Category: Operator category name.
// Tags: [tag0, ..., tagN]
// Requires: "required/header_1.h"
// Requires: <required/header2.h>
// Example: [example0_arg0, ..., example0_argN]
// Example: [example1_arg0, ..., example1_argN]
```

#### Description
  - Written description of operator, will be used to generate help text.
  - Required, only needs to be provided once per operator, not for each implementation.
  - If provided multiple times, whichever statement is parsed *first* by the buildsystem will be used.

#### Category
  - Name of the category the operator belongs to, used to group operators together in the generated help text.
  - This name will be displayed in-app as `<category_name> Operators`, e.g. `Vector Operators`.
  - Optional, if omitted the operator will be placed in the general "uncategorized" category.
  - Only needs to be provided once per operator, not for each implementation.
  - If provided multiple times, whichever statement is parsed *first* by the buildsystem will be used.

#### Tags
  - Comma separated list of tags inside square brackets.
  - Optional.
  - Tags are specific to the implementation directly following the metadata block.
  - If provided multiple times in one metadata block, tags will be combined.
  - [See tag list here](#metadata-tag-list)

#### Requires
  - Path to be `#include`d at the top level of the generated file.
  - Optional.
  - If one implementation `Requires` a file, its contents will be available to every implementation.
  - Should be provided one time per file to `#include`.

#### Example
  - Comma separated list of parameters to use for an example to be shown in the generated help text.
  - Optional, however any operator with zero examples will be printed as a `Notice` at built time.
  - All examples across all implementations of an operator will be included in the operators example list.
  - Should be provided one time per example.

### Metadata Tag List

#### `reversable`

  - This implementation is commutative, meaning the order of the parameters is reversable.
  - If used with `bigint_cast` or `real_cast`, the additional permutations will be marked reversable too.
  - Reversed implementations always have lower precidence than their non-reversed counterparts.
  - **Only available for operators with two parameters**.

#### `bigint_cast`

  - Every `BigInt` parameter in this implementation should also accept `Int` parameters. 
  - If used with `reversable`, the additional permutations will be marked reversable too.
  - `bigint_cast` permutations always have lower precidence than equivalent manual implementations.

#### `real_cast`

  - Every `Real` parameter in this implementation should also accept `Int` and `BigInt` parameters. 
  - If used with `reversable`, the additional permutations will be marked reversable too.
  - `real_cast` permutations always have lower precidence than equivalent `bigint_cast` permutations and manual implementations.

#### `no_expr`

  - The result from this operator should not be considered an *expression*, i.e. it does not need to be wrapped in parenthesis to avoid ambiguity. 
  - Optional, the default is that the result of every operator is an expression.
  - Applies to the entire operator, even if only specified for a single implementation.
