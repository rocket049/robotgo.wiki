I add a function ToImage, it convert C.MMBitmapRef to standard image.Image.

Usage:

```
func ToImage(bit C.MMBitmapRef) image.Image

p1 := robotgo.CaptureScreen()
defer robotgo.FreeBitmap(p1)
img1 := robotgo.ToImage(p1)
......
```

In order to use it, you shoud add these codes into your go.mod file because my pull request have not been merged now. It will be merged in release after v0.91.0.

```
require github.com/go-vgo/robotgo v0.91.0

replace github.com/go-vgo/robotgo v0.91.0 => github.com/rocket049/robotgo v0.91.1
```