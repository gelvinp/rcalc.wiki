# Adding new renderers

RCalc supports selecting from one of multiple renderers when the program opens, allowing for the same executable* to provide multiple ways of interacting with RCalc.

\* Windows is complicated about this.

The job of a renderer is to bridge between the user interface and the RCalc engine. The renderer is told what items are being added to/removed from the stack, when messages or errors need to be displayed, and when to check for renderer-specific commands. In response, the renderer forwards user input to the engine.

The renderer is responsible for maintaining the render loop and, by extension, the lifecycle of the application.

To implement a new renderer, follow these steps:

## Copy the renderer template

In `misc/Renderer template` is a folder named `template`. Copy this folder into `app/renderers`, and then rename it with the name of your new renderer.

The files `renderer_template.h` and `renderer_template.cpp` define and declare a class called `RendererTemplate`. Please rename these files and this class to fit your new renderer.

## Setup the renderer meta

In the file `renderer.py`, the following functions should be implemented according to your needs:

#### <ins>get_priority()</ins>

Should return a number. The priority of a renderer is used to determine the *default* renderer to use when RCalc starts (unless a default renderer is specified on the SCons command line). The enabled renderer with the highest number will be chosen.

#### <ins>is_available()</ins>

Should return `True` if the renderer should be allowed to be built and run.

#### <ins>meta()</ins>

Should return a dictionary with two keys:

- `header`: The path to the header that declares the class which inherits from `Renderer`.
- `class`: The name of the class which inherits from `Renderer`.

#### <ins>configure(env: "Environment")</ins>

Given the SCons `Environment`, do any neccesary configuration including enabling [modules](https://github.com/gelvinp/rcalc/wiki/Adding-new-modules).

Ensure that the line `env["enabled_command_scopes"].append(meta()['class'])` is present if your renderer will use the command system (recommended).

## Setup the build system

In the file `SCsub`, add any source files needed to the `env.app_sources` list. You can use Options defined on the SCons Environment object to conditionally include files or otherwise customize the build.

## Implement the renderer

In the file `renderer_template.cpp` (or whatever it has been renamed to), implement the following functions:

#### <ins>RendererTemplate()</ins>

In your Renderer constructor, please keep it simple. Do not do anything that could throw an exception or fail, as you will have a separate `init` phase later. It's recommended to only initialize variables, as well as [retrieve your command scope](#set-up-the-command-scope). In order for the `build_type=application` code-gen to work, your renderer must have a constructor which takes no arguments.

#### <ins>void early_init(const AppConfig& config, SubmitTextCallback cb_submit_text)</ins>

This is where your renderer should do its very early initialization, such as setting up logging and storing the *submit text* callback.

The AppConfig struct contains information about whether the user has requested quiet, verbose, or standard logging, and whether they have specified a path to a logfile. Use this information to initialize your logging engine(s), then call `Logger::set_global_engine` to enable logging throughout the application. `ImGuiRenderer::early_init` is a good example as to how this works. Please note that the `build_type=application` entrypoint will ensure the global logging engine is cleaned up on exit.

The `SubmitTextCallback` parameter is a `std::function` that takes a `std::string_view` parameter and returns void. This callback is your interface with the RCalc engine, use it to submit user input (and input on behalf of the user).

#### <ins>Result<> init()</ins>

This is when your renderer should do all of its initialization. Create windows, [load fonts and other assets](https://github.com/gelvinp/rcalc/wiki/Adding-new-assets), and perform any other initialization tasks. If everything initialized successfully, return `Ok()`, otherwise return `Err(ERR_INIT_FAILURE)`, optionally with a message describing the failure.

#### <ins>void render_loop()</ins>

This is the heart of the application lifecycle. When this function returns, the application will cleanup and exit. How you implement this function depends on the type of renderer you are implementing.

#### <ins>void cleanup()</ins>

This is where your renderer should clean up at the end of the application. Close windows, release resources, and perform any other cleanup tasks.

#### <ins>void display_info(std::string_view str)</ins>

This function will be called when the RCalc engine wants to display an informational message to the user. 

#### <ins>void display_error(std::string_view str)</ins>

This function will be called when the RCalc engine wants to display an error message to the user.

#### <ins>bool try_renderer_command(std::string_view str)</ins>

This function will be called when the user has submitted a command that is unrecognized by the Application scope. If the given command is valid, execute it and return `true`. If the command is not valid, return `false`, and the RCalc engine will call `display_error` with an appropriate message.

#### <ins>void add_stack_item(const StackItem& item)</ins>

This function will be called when a new value has been pushed onto the RPN Stack. Iterate over the `Displayable` linked list in `p_input`, process the `Value` in `result`, and display the item to the user. The renderer is expected to retain any information needed to continue displaying the item.

#### <ins>void remove_stack_item()</ins>

This function will be called when the top-most value on the RPN Stack has been popped. Discard any information regarding the most recently added stack item and stop displaying it to the user.

#### <ins>void replace_stack_items(const CowVec<StackItem>& items)</ins>

This function will be called when an operator or command has mutated the stack more than expected. Immediately discard all information regarding displayed stack items, and process the new stack items. The `CowVec` is ordered such that the first item is the oldest in the stack, and the last item is the newest in the stack.

## Set up the command scope

To support renderer commands, and expose them to the help text and autocomplete system, create and register a *command scope*. The name of the scope will be the name of the class that inherits from `Renderer` (whatever you renamed `RendererTemplate` to). Follow the below steps to set up the command scope.

#### <ins>Populate the scope with commands</ins>

Following the [Adding new commands](https://github.com/gelvinp/rcalc/wiki/Adding-new-commands) guide, register and implement commands for your renderer's scope.

If you have not implemented any commands for the scope, then `CommandScope<>` will not have the appropriate template specialization, and the next steps will fail to compile.

#### <ins>Retrieve and activate the command scope</ins>

In either your renderers constructor (recommended) or in an `init` function, retrieve its command scope. You can activate the scope directly in your constructor, or wait until an `init` function.

To retrieve the command scope, include the `app/commands/commands.h` header and call `CommandMap<scope_name>::get_command_map()`, replacing `scope_name` with the name of your renderer (for example, `CommandMap<RendererTemplate>::get_command_map()`). This function will return a `CommandMap<scope_name>&`, which you should store in your renderer class. Because the return value is a reference, it's recommended to do this during the constructor.

To activate the command scope, you must have access to the current `Application` instance's top-level command map. In the canonical `application` build type, you can include the `main/main.h` header, and call `Main::get_app().get_command_map()` for this purpose. Use this top-level param map as your argument to the `CommandMap<ScopeName>`'s `activate()` function, like so: `command_map.activate(Main::get_app().get_command_map());`

#### <ins>Use the command map to execute renderer commands</ins>

In your renderer's `try_renderer_command` function, you should execute the command and return true if it exists, and return false if it does not. Having the `CommandMap<scope_name>&` makes this trivial. An implementation of this function could be the following:

```c++
bool RendererTemplate::try_renderer_command(std::string_view str) {
    if (command_map.has_command(str)) {
        command_map.execute(str, *this);
        return true;
    }

    return false;
}
```