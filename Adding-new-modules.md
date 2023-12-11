# Adding new modules

RCalc has a flexible module system for incorporating third party code that ensures only the modules needed for the current build are linked.

There are three levels of module integration to choose from, and each level is a superset of all the levels before it.

## Bare modules

A bare module is just a directory under `modules/` with some files inside it. Ideally, these should be **only headers**, as no source files will be compiled or linked.

## Compiled modules

A compiled module is a bare module with a `SCsub` file inside. The `SCsub` file will be called by SCons, and is responsible for making sure any source files are compiled.

Inside the `SCsub` file, you will have access to `env` and `env_modules`. It is recommended to clone `env_modules`, make any needed changes to the cloned environment such as removing `-Werror` and/or `/WX`, and adding source files to the `env.modules_sources` list.

> [!IMPORTANT]  
> The `SCsub` file of a compiled module will only be evaluated if the module is *enabled*.
>
> If the module will be used by the core program regardless of renderer or platform, add the name of the module's directory to the `env_base["enabled_modules"]` list in the root `SConstruct` file.
>
> If the module will be used by a specific renderer, in the renderer's `renderer.py::configure(env)` function, append the name of the module's directory to the `env["enabled_modules"]` list.
>
> If the module will be used by a specific platform, in the platform's `detect.py::configure(env)` function, append the name of the module's directory to the `env["enabled_modules"]` list.
>
> The `SCsub` file *must* be present in order for a module to be enabled, therefore bare modules *cannot* be enabled.

## Configured modules

A configured module is a compiled module with a `module.py` file inside. The `module.py` file can optionally have two functions which will be called if the module is enabled:

#### <ins>get_opts(env)</ins>

Expected to return a List of SCons Variables objects. The SCons Environment object is given as the `env` parameter. You can use this function to, for example, give the user an option to dynamically or statically link a system library, or to use a built-in vendored library instead of the system library.

#### <ins>configure(env)</ins>

Use this function to perform any build-time configuration needed for the module, such as adding linker flags.

## Registering modules

If your module requires initialization and/or cleanup work to be performed before and/or after the application lifecycle, you can *register* the module.

> [!IMPORTANT]  
> Only **enabled** modules will be registered, and only **Compiled** or **Configured** modules can be enabled. Bare modules therefore cannot be registered.

To register the module, add a file to the module directory named `register_module.h`.

This file should declare two free functions:

`void initialize_<module_name>_module()`, and

`void cleanup_<module_name>_module()`.

For example:

```c++
/* modules/imgui_core/register_module.h */

#pragma once

void initialize_imgui_core_module();
void cleanup_imgui_core_module();
```

In a source file (such as `register_module.cpp`), implement the functions. Make sure this source file is included for compilation in the `SCsub` file.

The `initialize_*_module` function will be called after the global allocator is initialized, but before anything else in the program.

The `cleanup_*_module` function will be called before the global allocator is cleaned up, but after everything else in the program.