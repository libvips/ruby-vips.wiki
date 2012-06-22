ruby-vips only finalises vips images on GC. In other words:

a = Image.new(filename)
a = nil

will not release the resources associated with the image, you have to either request a GC explicitly, or wait for Ruby to GC for you. This can be a problem if you're processing many images.

ruby-vips uses a simple mark system to link images together. Instead, we should rely on vips8 to link images for us, then dropping 

... finish