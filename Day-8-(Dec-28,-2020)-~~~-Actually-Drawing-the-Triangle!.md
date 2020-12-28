# Progress Today

* [Drawing a triangle --> Drawing --> Framebuffers](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Framebuffers)

## Here are some major takeaways

### 1. A framebuffer object ( `VkFramebuffer`) references all of the `VkImageView` objects that represent the attachments specified during render pass creation.
* For this part of the tutorial, the only attachment is the color attachment.
* But, the image that we have to use for the attachment depends on which image the swap chain returns when we get one for presentation.
* This means, we have to create a framebuffer for **all of the images in the swap chain** and use the one that matches up with the retrieved image at drawing time.
* So basically, the VkImageView represents attachments, like the color attachment, and a framebuffer object references a VkImageView object.
  * _VkFramebufferobject --> VkImageView object  --> attachments (specified during render pass)_
* This is kinda confusing, so I found this picture from the LunarG website from a [separate tutorial](https://vulkan.lunarg.com/doc/view/1.2.162.0/mac/tutorial/html/12-init_frame_buffers.html).
![Framebuffer picture](https://vulkan.lunarg.com/doc/view/1.2.162.0/mac/tutorial/images/FrameBuffers.png)
   * a


# See ya!