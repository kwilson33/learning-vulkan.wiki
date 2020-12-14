# Progress Today (and major takeaways)

I made it through these pages today of the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction).
* [Drawing a triangle --> Setup --> Physical devices and queue families](https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Physical_devices_and_queue_families)
*  [Drawing a triangle --> Setup --> Logical device and queues](https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Logical_device_and_queues)

## Here are some major takeaways

### 1. Almost every command in Vulkan, from drawing to uploading textures, requires commands to be submitted to a queue.
* There are different types of queues that originate from different queue families and each family of queues allows only a **subset of commands**.
   * For example, some queues may only accept processing of compute commands.

# See ya!