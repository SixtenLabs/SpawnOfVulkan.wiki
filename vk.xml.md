This is the official [Vulkan Specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/1.0/src/spec/vk.xml) from Khronos. We are going to use it to generate our C# code that will eventually allow us to use Vulkan in a C# project.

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

To utilize this file we are going to create an xml schema file from it (xsd) using visual studio. Open vk.xml in Visual Studio, the select XML menu and Create Schema menu item. With this xsd file we will be able to generate an object model (classes) using xsd.exe utility from the command line. Once we have generated this object model we will be able to use SixtenLabs.Spawn to load the vk.xml data into this object model (deserialize the xml into the classes we generated).

This will get us to a point where we can start using the data from the xml file to generate code.
