# Progress Today

I made it through these pages today of the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction). I started the **Graphics pipeline basics** part of **Drawing a triangle** after a 1 day break.

* [Drawing a triangle --> Graphics pipeline basics --> Introduction](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Introduction)

## Here are some major takeaways

### 1. The graphics pipeline in Vulkan is almost completely immutable, unlike older APIs like OpenGL and Direct3D,
* This means that you will have to create multiple pipelines to perform different combinations of states you want to use. For example, one pipeline may include the `Fragment shader` while another won't.
* This takes time, but because all the steps are known in advance the driver can optimize it much better/faster (`ahead of time compilation` vs `just in time compilation`) 

### 2. The graphics pipeline in Vulkan and `fixed-function` stages vs `programmable` stages,
![Graphics pipeline](https://vulkan-tutorial.com/images/vulkan_simplified_pipeline.svg) _Image from the Vulkan tutorial_
* The yellow stages, like the `Fragment shader` are `programmable` which means you can use your own code to do the operations _exactly_ as you want.
* On the other hand, green stages, like `Rasterization` are `fixed-function` stages meaning you can tweak their operations a little using parameters, but the way they work is predefined by the Vulkan API.

### 3. The `geometry shader` (a `programmable` stage) is not used much in today's applications.
* The geometry shader is run on every primitive (like a triangle) and can discard it or output more prims than came in.
* This is similar to the `tessellation shader`, except it's more flexible. The performance is not very good, and so it's not used often.


### 4. Shader code in Vulkan has to be specified in a bytecode format called `SPIR-V`.
* This is different than human-readable syntax like `GLSL` (_OpenGL shading language_) and `HLSL` (_High Level Shading Language used for DirectX_)
* `SPIR-V` is designed to be used with both Vulkan and OpenCL. It is used for both `graphics` and `compute` shaders.
* The benefit is that compilers written by GPU vendors to turn shader code into company specific code are way less complex. 
* Also, with a more straighforward format, Vulkan uses `SPIR-V` in hopes that shader code is more shareable and not rejected based on different companies.
* `SPIR-V` does NOT need to be written by hand. Khronos (the company that makes Vulkan) has their own vendor-independent compiler than compiles `GLSL` into `SPIR-V`. The compiler verifies that the `GLSL` code is compliant with the `SPIR-V` standards. There are other compilers that do this, for example `glslc.exe` made by Google. The benefit of using Google's compiler is that it uses the same parameter format as well-known compilers like GCC and Clang, and has some extra functionality like _includes_. Both these compilers are included in the Vulkan SDK.


# See ya!