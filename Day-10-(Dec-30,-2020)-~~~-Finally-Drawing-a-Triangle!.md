# Progress Today

* [Drawing a triangle --> Drawing --> Rendering and presentation](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Rendering_and_presentation)



## Here are some major takeaways

### 1. There are two ways of synchronizing swap chain events: `fences` and `semaphores`.
* They're both objects that can be used for coordinating ops by having one operation signal and another op wait for a `fence` or `semaphore` to signal.
* `Fences` are mainly designed to sync your app itself with the rendering operation. 
    * Fences can be accessed from your program using calls like `vkWaitForFences`. 
* `Semaphores` are used to sync operations within or across `command queues`.
    * We want to sync the queue ops of draw commands and presentation, so `semaphores` are the best fit for this tutorial.

# See ya!