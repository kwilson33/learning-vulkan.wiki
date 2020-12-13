# Progress Today (and major takeaways)

## Here are some major takeaways

### 1. Validation layers are pretty confusing. It wasn't until I got into **message callbacks* that I realized how deep they went. There is a lot that goes into getting them working, but they are very useful.
This is a method used for callbacks (which you can handle yourselves in Vulkan so the messages don't go just to stdout). Each of the input parameters can be many values themselves.

```c++
static VKAPI_ATTR VkBool32 VKAPI_CALL debugCallback(
    VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity,
    VkDebugUtilsMessageTypeFlagsEXT messageType,
    const VkDebugUtilsMessengerCallbackDataEXT* pCallbackData,
    void* pUserData) {

    std::cerr << "validation layer: " << pCallbackData->pMessage << std::endl;

    return VK_FALSE;
}
```
For example, the `messageSeverity` parameter of type `VkDebugUtilsMessageSeverityFlagBitsEXT ` can be:
* `VK_DEBUG_UTILS_MESSAGE_SEVERITY_VERBOSE_BIT_EXT`: Diagnostic message
* `VK_DEBUG_UTILS_MESSAGE_SEVERITY_INFO_BIT_EXT`: Informational message like the creation of a resource
* `VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT`: Message about behavior that is not necessarily an error, but very likely a bug in your application
* `VK_DEBUG_UTILS_MESSAGE_SEVERITY_ERROR_BIT_EXT`: Message about behavior that is invalid and may cause crashes


It's pretty cool though, because the way these values are setup allows for using comparisons to check like 
```c++
  if (messageSeverity >= VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT) { 
     // Message is important enough to show
}
```

To get this callback method to work, you have to explicitly tell Vulkan about it.  
`VkDebugUtilsMessengerEXT debugMessenger;`  
It definitely wasn't an understatement when I heard Vulkan was very verbose...
