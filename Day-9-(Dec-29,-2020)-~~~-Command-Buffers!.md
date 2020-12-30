# Progress Today

* [Drawing a triangle --> Drawing --> Command buffers](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Command_buffers)

## Here are some major takeaways

### 1. Commands in Vulkan are not executed directly using function calls.
* You have to record all of the operations you want to do in `command buffer` objects.
* This allows the setting up of the drawing commands to be done in advance and in multiple threads.

### 2. Command buffers themselves are stored in a `command pool`.

# See ya!