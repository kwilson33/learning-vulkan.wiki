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


# See ya!