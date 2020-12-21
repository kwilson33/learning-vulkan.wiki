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

### 3.

# See ya!