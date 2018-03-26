When working with lossy image formats like JPEG, you can control how much the output image will be compressed by specifying its "quality".

## MiniMagick

The quality of the output JPEG image is specified using the [`-quality`](http://www.imagemagick.org/script/command-line-options.php?#quality) option, which you can specify as a saver option:

```rb
ImageProcessing::MiniMagick
  .resize_to_limit(400, 400)
  .saver(quality: 75) # specify quality
  .call(image)
```

## Vips

The quality of the output JPEG image is specified using the `:Q` saver option:

```rb
ImageProcessing::MiniMagick
  .resize_to_limit(400, 400)
  .saver(Q: 75) # specify quality
  .call(image)
```