Previously we offered a product called "clang-tidy for Unreal Engine" as a commercial subscription, which hooked into the Unreal Engine build process and ran a modified version of [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) for each C++ file in your project.

<u>**This project fully replaces clang-tidy for Unreal Engine.**</u> If you're still using that product under a free or custom license, we recommend switching to this fork of Clang instead. It's [much faster](https://github.com/RedpointGames/llvm-project/wiki/Performance) than clang-tidy for Unreal Engine, and is actively maintained.

## "clang-tidy for Unreal Engine" was slow

The "clang-tidy for Unreal Engine" project worked by adding additional commands to the action graph, which meant that you'd parse your C++ code twice - once under MSVC, and a second time for clang-tidy to run. The compilation time impact of this meant our larger paying customers of "clang-tidy for Unreal Engine" generally ended up licensing it to only run on build servers, as it was too slow to run on developer machines.

Not only does this mean that we weren't licensing it at at a scale to dedicate resources to supporting/maintaining it, but it was also far less ideal as a development experience for our customers - for a developer working on C++ code, finding out that you have a regression on an overnight build is a much poorer development experience that finding out immediately as you're developing on your local machine.

## "clang-tidy for Unreal Engine" was brittle

In order to add additional commands to the Unreal Engine action graph, the "clang-tidy for Unreal Engine" project would patch UnrealBuildTool. Whenever Epic made changes to UnrealBuildTool, the patches were liable to break. This meant that we had to maintain not only our changes to clang-tidy, but also update our patching code for each new engine version.

In contrast, this fork of Clang/LLVM executes and appears like the normal version of Clang to UnrealBuildTool. No patches or changes need to be made to any of the Unreal Engine build infrastructure for it to work, which makes it work with any engine version, and we don't have to worry about changes that Epic Games makes.