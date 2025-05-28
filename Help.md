To compile && execute
Install the latest Vulkan SDK https://vulkan.lunarg.com/ and be sure to have the env variable VULKAN_SDK properly set to your Vulkan SDK installation folder.

Compile shaders (Windows && Linux) :

bin/shaders_compil.sh
List existing presets

cmake --list-presets

"windows-debug"              - Debug
"windows-release"            - Release
"linux-debug"                - Debug
"linux-release"              - Release
Configure with a preset

cmake --preset windows-release
Compile with a preset

cmake --build --preset windows-release
Launch from the root directory

build/windows-release/PoulpeEngine