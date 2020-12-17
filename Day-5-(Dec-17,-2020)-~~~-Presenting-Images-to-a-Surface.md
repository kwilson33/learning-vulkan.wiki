# Progress Today (and major takeaways)

I made it through these pages today of the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction). I started the **Presentation** part of **Drawing a triangle** after a 2 day hiatus.
* [Drawing a triangle --> Presentation --> Window surface](https://vulkan-tutorial.com/Drawing_a_triangle/Presentation/Window_surface)

## Here are some major takeaways

### 1. Vulkan can't interface directly with the window system on its own.
* Remember, the GLFW library is used to create a window to begin with, since Vulkan doesn't include tools for the creation of a window either.
* To make a connection between the two, you need to use the WSI (Window System Integration) extensions.
* The first WSI extension is `VK_KHR_surface`. It exposes a `VkSurfaceKHR` object that represents an abstract type of surface to present rendered images to.
* GLFW has a function (`glfwCreateWindowSurface`) to take care of the filling in of the VkSurfaceKHR object. The creation is platform specific (as in Windows vs Mac vs Linux).
### 2. The window surface can influence physical device creation (as in what queue families the device needs).
* It's possible that the queue family supporting drawing commands (called `graphicsFamily` in the tutorial code) doesn't overlap with queue family supporting presentation. If there are two separate queue families, this may change the possibilities for physical devices.
* So, the window surface must be created right _after_ instance creation and _before_ physical device selection.




# See ya!