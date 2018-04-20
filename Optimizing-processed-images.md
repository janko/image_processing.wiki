After images have been processed, you might want to additionally optimize them to reduce their filesize. The [image_optim](https://github.com/toy/image_optim) gem does this:

```rb
require "image_optim"

thumbnail = ImageProcessing::Vips
  .resize_to_limit(400, 400)
  .saver(quality: 85)
  .call(image)

image_optim = ImageOptim.new(...)
image_optim.optimize_image!(thumbnail.path)
thumbnail.open # refresh file descriptor

thumbnail # optimized thumbnail
```