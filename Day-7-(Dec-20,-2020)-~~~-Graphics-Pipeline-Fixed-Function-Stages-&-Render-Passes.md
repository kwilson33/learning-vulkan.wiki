# Progress Today

I made it through these pages today of the [official Vulkan tutorial](https://vulkan-tutorial.com/Introduction).
* [Drawing a triangle --> Graphics pipeline basics --> Fixed functions](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Fixed_functions)

* [Drawing a triangle --> Graphics pipeline basics --> Render passes](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Render_passes)

* [Drawing a triangle --> Graphics pipeline basics --> Conclusion](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Conclusion)




## Here are some major takeaways

### 1. Today I started by taking care of the `fixed-function` stages and some other parts of the Vulkan graphics pipeline.
* The stages/parts I took care of today were (in order)
   * Vertex input
   * Input assembly
   * Viewport and scissors
   * Rasterizer
   * Multisampling (filled in, disabled for now)
   * Depth and stencil testing (not really filled in, disabled for now)
   * Color blending
   * Dynamic states (not filled in, disabled for now)
   * Pipeline layout

### 2. You can specify how you'd like your vertex input data to be assembled.
* This is done through the `topology` member of the `VkPipelineInputAssemblyStateCreateInfo` struct. Some of the options are:
    * `VK_PRIMITIVE_TOPOLOGY_POINT_LIST`: points from vertices
    * `VK_PRIMITIVE_TOPOLOGY_LINE_LIST`: line from every 2 vertices without reuse
    * `VK_PRIMITIVE_TOPOLOGY_LINE_STRIP`: the end vertex of every line is used as start vertex for the next line
    * `VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST`: triangle from every 3 vertices without reuse. **USED IN THE TUTORIAL**

### 3. The rasterizer performs depth testing, face culling, and the scissor test.
* The rasterizer takes the geometry that is shaped by the vertices from the `vertex shader` and turns it into fragments to be colored by the `fragment shader`.
* The rasterizer can also be configured to do `wireframe rendering` by just outputting the edges.
* You can customize how the fragments are generated for geometry.
   * FILL (fills in the area of the polygon with fragments) **USED IN THIS TUTORIAL**
   * LINE
   * POINT
* You also specify in the rasterizer what order of vertices means the polygon is front-facing (clockwise or counterclockwise).

### 4. How multisampling works (this chapter only briefly goes into it, there's a whole chapter about it on the tutorial much later)
* Multisampling needs to be specified for the pipeline through a struct (like everything else in Vulkan).
* Basically, multisampling uses multiple points for a pixel (4x is good) to best see what areas the polygon covers. This helps reduce aliasing on edges of polygons, where just using one sampling point may not give a good representation of how much the polygon covers. 
* Multisampling is more efficient than rendering to a higher resolution and downscaling. 
   * This is because, even if 4 sampling points for a single pixel are covered, the `FS` is still only run once for that pixel by interpolating the covered points at the pixel center. With rendering to a higher resolution you might be rendering more than you need to, just to get rid of some aliasing.
![Multisampling](https://vulkan-tutorial.com/images/antialiasing.png)  
_Image from the Vulkan tutorial_

# See ya!