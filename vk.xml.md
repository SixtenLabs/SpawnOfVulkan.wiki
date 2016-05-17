This is the official [Vulkan Specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/1.0/src/spec/vk.xml) from Khronos. We are going to use it to generate our C# code that will eventually allow us to use Vulkan in a C# project.

This page will hold notes about the structure of the vk.xml file and how we are going to utilize it in our generator to create usable code.

* registry - root xml node
* comment - single node that holds copyright and permission comments.
* vendorids - Vulkan vendor IDs for physical devices without PCI vendor IDs
* tags - Vulkan vendor/author tags for extensions and layers
* types - Vulkan type definitions
* enums - Vulkan enumerant (token) definitions.
* commands - Vulkan Command Definitions
* feature - Vulkan API interface definitions
* extensions - Vulkan extension interface definitions