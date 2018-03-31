This guide will show you how you can split a PDF into multiple images, one for each page.

## MiniMagick

```rb
page_count = MiniMagick::Image.open(pdf_path).pages.count

pipeline = ImageProcessing::MiniMagick
  .source(pdf_path)
  .convert("jpg")

images = 0.upto(page_count - 1).map do |page_number|
  pipeline.loader(page: page_number).call
end

images #=>
# [
#   #<Tempfile ...>, (page 1)
#   #<Tempfile ...>, (page 2)
#   ...
# ]
```

## Vips

```rb
page_count = Vips::Image.new_from_file(pdf_path).get("pdf-n_pages")

pipeline = ImageProcessing::Vips
  .source(pdf_path)
  .convert("jpg")

images = 0.upto(page_count - 1).map do |page_number|
  pipeline.loader(page: page_number).call
end

images #=>
# [
#   #<Tempfile ...>, (page 1)
#   #<Tempfile ...>, (page 2)
#   ...
# ]
```