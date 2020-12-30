# Progress Today

* [Drawing a triangle --> Drawing --> Command buffers](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Command_buffers)

## Here are some major takeaways

### 1. Commands in Vulkan are not executed directly using function calls.
* You have to record all of the operations you want to do in `command buffer` objects.
* This allows the setting up of the drawing commands to be done in advance and in multiple threads.

### 2. Command buffers themselves are stored in a `command pool`.

### 3. You need to record a `command buffer` for every image in the `swap chain`.
* This is because, one of the drawing commands (what will be stored in the `command buffer` in this part of tutorial) involves binding the right `VkFramebuffer`. And, each `VkFramebuffer` references an image in the `swap chain`.

### 4. To start 'recording' a `command buffer` you use a small `VkCommandBufferBeginInfo` struct.
* You fill in a little information about the usage of this command buffer.

### 5. Then, you need to start a `render pass` to actually start drawing! This will help fill in the `command buffers` with, well, commands!
* We defined the main `render pass` earlier, but there are still some things each `render pass instance` needs to know before it can start like:
   * The render area (where shader loads and stores will happen)
   * The framebuffer it will use (we created framebuffers for each swap chain image)
   * What value to use when clearing the screen.


# See ya!