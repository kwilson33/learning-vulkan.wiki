# Progress Today (and major takeaways)

I made it through these pages today of the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction).
* [Drawing a triangle --> Setup --> Physical devices and queue families](https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Physical_devices_and_queue_families)
*  [Drawing a triangle --> Setup --> Logical device and queues](https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Logical_device_and_queues)

## Here are some major takeaways

### 1. Almost every command in Vulkan, from drawing to uploading textures, requires commands to be submitted to a queue.
* There are different types of queues that originate from different queue families and each family of queues allows only a **subset of commands**.
   * For example, some queues may only accept processing of compute commands.

### 2. You can create multiple logical devices from a single physical device. 
* `Logical devices` interface with `physical devices`. `Logical devices` are similar to instances and describe the features you want to use. The `physical device` I'm using is listed below, copied from my console where I printed it out.
```txt
Physical device set to: AMD Radeon R9 200 / HD 7900 Series
```
* `Logical devices` don't interact directly with `instances`.

# See ya!