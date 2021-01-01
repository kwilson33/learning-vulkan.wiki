# Progress Today

**Happy New Year!!** Unfortunately I've been sidetracked recently, but I'm glad that today I was finally able to fit some time in to continue learning Vulkan. What better way to start the New Year than finishing the first major leg of my Vulkan learning journey.

Finished:
* [Drawing a triangle --> Drawing --> Rendering and presentation](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Rendering_and_presentation)

## Here are some major takeaways

### 1. Since I got kinda cut-off in the middle of the last day, I want to re-iterate what I was doing when I left off, which was defining a `subpass dependency`.
* The purpose of `subpass dependencies` is to control the image layout transitions during the render pass, that are taken care of by the `subpasses`.
    * `Render pass` --> `subpasses` --> `subpass dependencies`
* The reason we have to specify a `subpass dependency` is because one of the two built-in transitions for the `render pass` assumes the picture is ready at the beginning of the pipeline, when it really isn't. Using a `subpass dependency` we can tell the `render pass` to wait until the image is ready.

### 2. I was running into an issue because I didn't retrieve the queue handle correctly for the presentation queue. 
* In `createLogicalDevice()` I was doing this:
```C
vkGetDeviceQueue(device, indices.presentationFamily.value(), 0, &graphicsQueue);
```
instead of this:
```C
vkGetDeviceQueue(device, indices.presentationFamily.value(), 0, &presentationQueue);
```

### 3. The stages that the current frame have progressed through are idle and could be used for the next frame (like pipelining instructions in a CPU). You can extend your allow multiple `frames in-flight`.
* The app is submitting work very fast to `drawFrame()` but doesn't check if any of it finishes.
     * If the CPU is submitting work faster than the GPU can keep up with, then the queue will fill up with work. We can fix this by allowing the GPU to process multiple frames at once.
* To do this, you have to define how many frames can be processed in parallel and give a set of semaphores to each frame.
* And, when you're drawing a frame using `drawFrame()` you have to make sure you advance to the next frame, because the way it was first written was to do one frame (with a set of semaphores) at a time, but you have to keep track of which frame is being drawn in `drawFrame()` so the frame uses the right semaphores.

### 4. However, all of that above isn't enough for CPU-GPU synchronization. To do this, use `fences`. Similar to `semaphores` except we actually wait for them in our own code.
* Without implementing `fences`, we still don't actually prevent more than the max # of frames from being submitted. Before implementing `fences`, there is only GPU-GPU synchronization but no CPU-GPU synchronization to keep track of how work is going.
    * Might be using the frame A objects while frame A is still in-flight.


# See ya!