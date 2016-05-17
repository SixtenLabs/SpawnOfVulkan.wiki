To handle mapping data from the official vk.xml file, we need to turn the vk.xml data into objects that we can query during the mapping process.

To do this we are leveraging a few tools built into Visual Studio.

Step 1 - Create XSD

Create an xsd from the xml. To do this simply open the xml file in visual studio, select the XML menu and select Create Schema.

Step 2 - Create objects (classes) from the XSD file.

Open command line to the directory where you have your XSD file. Run the following command

xsd.exe vk.xsd /c

This will create a vk.cs file with all the classes needed to represent the data in vk.xml file.

VulkanSpec.cs has the ability to load the data from the xml file into the object classes we created.
It takes a type of registry (which was created by our tool and represents the complete object model from the vk.xml).

You can tell it to load this from the file system or directly from the github home of vk.xml. This is controlled in the VulkanSettings.cs class.
