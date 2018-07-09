A [watermark](https://en.wikipedia.org/wiki/Watermark) can be applied to an image during processing.

## MiniMagick

From the [composite documentation](http://www.imagemagick.org/script/command-line-options.php#composite):
> Take the first image 'destination' and overlay the second 'source' image according to the current -compose setting. The location of the 'source' or 'overlay' image is controlled according to -gravity, and -geometry settings.

```rb
watermark = ImageProcessing::MiniMagick.call(File.open("path/to/watermark.jpg"))

ImageProcessing::MiniMagick
  .source(original)
  .append(watermark.path) 
  .compose('Over')      # Apply the watermark 'over' the source
  .gravity('SouthEast') # Apply the watermark in the bottom right corner
  .geometry('+10+10')   # Apply the watermark 10 pixels up and left from 'gravity' setting
  .composite            # Perform composition on two images
  .call                 # Apply operation
```

## Vips
**TODO**