# Welcome to the goguigl wiki!
## 
##

## **Getting Started**

First you need to get the library. Use `go get github.com/anbcodes/goguigl` it should give you no output.

then download this 

<a href="https://raw.githubusercontent.com/anbcodes/goguigl/master/examples/font/font.png" download="font.png">font file</a>

Then you need to make a file and put the following code into it 
``` golang
package main

import (
	"runtime"

	"github.com/anbcodes/goguigl/gui"
	"github.com/go-gl/gl/v4.1-core/gl"
	"github.com/go-gl/glfw/v3.2/glfw"
)

func windowSizeCallback(w *glfw.Window, wd, ht int) {
	fwidth, fheight := gui.FramebufferSize(w)
	gl.Viewport(0, 0, int32(fwidth), int32(fheight))
}

}
func main() {
	runtime.LockOSThread()
	w := gui.InitGlfw()
	gui.InitOpenGL()
	w.SetSizeCallback(windowSizeCallback)
	screen := gui.NewScreen(w)
	screen.InitGui("font/font.png", "font/font.json", "button.png", "")
	guimousebuttoncallback := screen.MouseButtonCallback()
	guicursorposcallback := screen.CursorPosCallback()
	w.SetMouseButtonCallback(guimousebuttoncallback)
	w.SetCursorPosCallback(guicursorposcallback)
	for {
		gl.Clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT)
		screen.Update()
		glfw.PollEvents()
		w.SwapBuffers()
	}
}

```
So what this does is it makes a GLFW window and puts a button on it.

***

``` golang
import (
	"runtime"

	"github.com/anbcodes/goguigl/gui"
	"github.com/go-gl/gl/v4.1-core/gl"
	"github.com/go-gl/glfw/v3.2/glfw"
)
```
This imports the library and OpenGL and GLFW.