Clang for Unreal Engine contains an experimental include-what-you-use analyser that detects unused `#include` directives in source and header files, and emits a warning diagnostic when they are found.

It currently only detects *completely unused headers*. It won't recommend forward declarations or narrowing headers for transitive includes like the [include-what-you-use](https://github.com/include-what-you-use/include-what-you-use) tool does, because it doesn't yet have knowledge about transitive includes that shouldn't be narrowed (such as `cstdio` not being narrowed to `stdio.h`).

It's also experimental because it might detect a header as unused, even though it is used. If you encounter this scenario, please [open an issue](https://github.com/RedpointGames/llvm-project/issues/new) with example code that reproduces it so it can be fixed.

To turn on the include-what-you-use analyser in a folder, set `IWYUAnalysis` to `true` in a `.clang-rules` file:

```yaml
Namespace: # ...
IWYUAnalysis: true
```

**IMPORTANT:** The configuration format for turning on the include-what-you-use analyser is expected to change in future when we add additional configuration options for controlling narrowing of transitive dependencies. If you enable the include-what-you-use analyser, you should expect to have to update your `.clang-rules` files at some point in a newer version of Clang for Unreal Engine.