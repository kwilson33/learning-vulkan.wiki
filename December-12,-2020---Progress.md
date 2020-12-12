# Progress Today (and major takeaways)
I made it through these pages today in the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction).
* [Drawing a triangle --> Setup --> Instance](https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Instance)

## Here are some major takeaways
### 1. General pattern that object creation function parameters in Vulkan follow
    
    Pointer to struct with creation info
    Pointer to custom allocator callbacks, always nullptr in this tutorial
    Pointer to the variable that stores the handle to the new object

    Example) VkResult result = vkCreateInstance(&createInfo, nullptr, &instance);



***
