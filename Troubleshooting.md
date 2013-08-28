## Reading Exif data throws an error

### Example Code

```ruby
img = VIPS::Image.new("img.jpg")
img.get("exif-ifd0-Orientation") 
VIPS::Error: VIPS error: vips_image_get: field "exif-ifd0-Orientation" not found
```

This is most commonly a result of a mismatched version of ruby vips and libvips. It is recommended to remove both, and reinstall. Generally speaking, this is a result of upgrading rubyvips without upgrading libvips and/or its dependencies.

Originally discussed: [#44](https://github.com/jcupitt/ruby-vips/issues/44)