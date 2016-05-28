This is the official [Vulkan Specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/1.0/src/spec/vk.xml) from Khronos. This file will be used to generate C# code that will eventually allow use of Vulkan in a C# project.

Here is the rough outline of what is included in the vk.xml

* registry - root xml node
* comment - single node that holds copyright and permission comments.
* vendorids - Vulkan vendor IDs for physical devices without PCI vendor IDs
* tags - Vulkan vendor/author tags for extensions and layers
* types - Vulkan type definitions
* enums - Vulkan enumerant (token) definitions.
* commands - Vulkan Command Definitions
* feature - Vulkan API interface definitions
* extensions - Vulkan extension interface definitions

The vk.xml file is parsed and mapped into custom classes using Automapper. These classes are then mapped again to Spawn classes used to generate code files. Two mappings are needed because the first mapping allows for intelligent querying to build the appropriate mappings to the code generator.
