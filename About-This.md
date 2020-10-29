I add function ToImage, it convert C.MMBitmapRef to standard image.Image.

In order to use it, you can edit go.mod, add follow codes:

```
require github.com/go-vgo/robotgo v0.91.0

replace github.com/go-vgo/robotgo v0.91.0 => github.com/rocket049/robotgo v0.91.1
```