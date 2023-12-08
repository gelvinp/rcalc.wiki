# Adding new commands

[Jump to the quick reference guide](#quick-reference-guide)

RCalc's commands allow for lower level access to the application and to the stack that operators can't provide, from copying values into the clipboard to accessing runtime type information and quitting the application.

Because RCalc can use many different renderers, even within the same binary, or be built as a library with no renderers at all, the command system needs to be flexible in which commands are recognized, used for autocomplete, and described in the built-in help text.

## Commands are class member functions

Every command is actually a member function operating on an instance of a class. The class that the command belongs to is called its `scope`. The function always takes zero parameters and returns nothing.

As an example, the `\clear` command is a function defined in the `Application` class, which uses its access to the application's stack to remove all its items.

Meanwhile, the `\help` command is defined in both the `ImGuiRenderer` and `TerminalRenderer` classes, as it is the renderer's job to display the built-in help text in whatever method is best suited. Because only one renderer instance exists at runtime, there is no ambiguity over which function should be executed.

When the application receives a command submitted by the user, it first checks to see if the command belongs to the `Application` scope, executing it if so. If the command does not belong to the `Application` scope, it sends the command to the renderer to evaluate.

## Registering a new command

Because commands are class member functions, they must be forward-declared in the class definition. Use the `REGISTER_COMMAND` macro found in `app/commands/commands.h` header to declare your new command with the function name and signature expected by the command system. Ensure the macro is placed in a public section.

> [!IMPORTANT]  
> A class participating in the command system **must** be placed directly in the `RCalc` namespace.

For example:

```c++
namespace RCalc {

class Application {
public:
    ...

    REGISTER_COMMAND(Application, Clear);
    
    ..
};

class ImGuiRenderer {
public:
    ...

    REGISTER_COMMAND(ImGuiRenderer, Quit);
    
    ..
};

}
```

`REGISTER_COMMAND` has two parameters, the *scope name* and the *command name*. The scope name **must** exactly match the name of the class, and the command name must not contain spaces or any other character that cannot appear in the name of a function.

## Implementing a new command

Now that the command name is registered inside the class, the body of the function can be implemented. All commands are implemented in a light DSL-like wrapper around C++. Then, the python buildsystem parses these command definitions and generates the C++ glue code needed to bring the system to life.

To demonstrate, here is one implementation of the `\quit` command:

```c++
/* app/commands/imgui_renderer_commands.inc */

// @RCalcCommand
// Description: Quits RCalc.
// Alias: q
// Requires: "app/renderers/imgui/imgui_renderer.h"
RCALC_CMD(ImGuiRenderer, Quit) {
    p_backend->close_requested = true;
}
```

Here I've placed the definition of the 'Clear' command in a file called `imgui_renderer_commands.inc`, under the `app/commands` directory. At build time, SCons will look for command implementations in files in this directory with the `.inc` extension.

> [!IMPORTANT]  
> Notice how there are no `#include` statements at the top of this file.
> As the `.inc` extension might give away, these files are not compiled directly, but are instead included in the much larger `app/commands/commands.<enabled_scopes>.gen.cpp`.
> Everything in the `.inc` files will end up inside the `RCalc` namespace. As such, any files `#include`d here will almost certainly cause problems. Please see [here](#requires) for details on to request top-level `#include`s from the build system.

Let's break down this example line by line.

`// @RCalcCommand` announces the start of a metadata block. The block comprises comments describing a command, and ends with the command declaration of the command being described.

`// Description: Quits RCalc.` gives a description to our command, which will appear on the built-in help page. Every command is required to have a description, and not including one is a build-time error.

`// Alias: q` gives the `\quit` command an alias: `\q`. 

`// Requires: "app/renderers/imgui/imgui_renderer.h"` tells the command system that this implementation needs the `ImGuiRenderer` header file.

`RCALC_CMD`, the command declaration, is a macro which expands into a function definition. The macro has two parameters, the *scope name*, and the *command name* which must match exactly with the `REGISTER_COMMAND` macro. 

## Quick Reference Guide

### Command Registration

`REGISTER_COMMAND(<scope_name>, <command_name>);`
  - Must be part of the public section of the scope's class definition.

### Command Declaration

`RCALC_CMD(<scope_name>, <command_name>)`
  - Scope and command names must have a matching `REGISTER_COMMAND`.
  - No parameters, no return value.

### Metadata Block

```
// @RCalcCommand
// Description: Command description.
// Alias: Command alias.
// Requires: "required/header_1.h"
// Requires: <required/header2.h>
```

#### Description
  - Written description of command, will be used to generate help text.
  - Required.

#### Alias
  - Alternative name to invoke the command with. Should be provided without the leading backslash (e.g. `Alias: q`)
  - Optional
  - If provided multiple times, the command will have multiple aliases.

#### Requires
  - Path to be `#include`d at the top level of the generated file.
  - Optional.
  - If one command `Requires` a file, its contents will be available to every command, regardless of scope.
  - Should be provided one time per file to `#include`.
