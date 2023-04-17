# Application

`impress.Application` is the basic struct of GUI application. It's a borders of the main window, a source of events from a user, and something under the hood.

To create application `impress.Application` and close it after all:

```
app := impress.NewApplication(image.Rect(0, 0, 640, 480), "Main")
defer app.Close()
```

`image.Rect()` is a coordinates of the main window. A rectangle contains the upper left corner (x = 0, y = 0) and the bottom right corner (x = 640, y = 480) coordinates. `x` points a column in pixels (from left to right), and `y` points a row (from top to bottom). The "Main" string is a window title.

`app.Close()` at the end will hide the application window and do something else.

The `app.Sync()` should finalize draw calls.

```
app.Sync()
```

One more thing. We plan to wait until the user destroy something in an application:

```
for {
	action := <-app.Chan()
	if action == event.DestroyEvent || action == event.KeyExit {
		break
	}
}
```

Where `action := <-app.Chan()` is a event like a mouse action, keyboard action, etc. `app.Chan()` func returns an event channel, by the way.

# Window

Even if you don't like windows, you usually need a white place for drawing. The `app.NewWindow()` parameters are the size and background color, for example:

```
w := app.NewWindow(image.Rect(0, 0, 320, 480), color.RGBA{255, 255, 255, 0})
defer w.Drop()
```

First `image.Rect` is a place within an application borders. Values of `color.RGBA` are RGB, as always 0..255 each.

Typically, an application opens and closes many windows in a lifetime. `w.Drop()` is necessary to hide the window and release its resources.

In a real application, sizes and colors already exist inside the styles and palettes config. But in this example they are created as new.

See [example](https://github.com/codeation/impress/blob/master/examples/simple/simple.go)

# Event loop

GUI application receives events. An event can change the state of an application. The application redraws its state to keep user in touch. And again and again.

In general, the event loop looks like this:

```
for {
	action := <- app.Chan()
	if isExitAppAction(action) {
		return
	}

	changeAppState(action)

	if len(app.Chan()) == 0 {
		redrawAppState()
		app.Sync()
	}
}
```

The event loop continues forever until the user closes the application. `isExitAppAction(action)` is place to check if the event caused the application to quit immediately.

If the application continues to run, then it's time to change the application's state in `changeAppState(action)`. The state of the application may remain the same if it is a useless event.

`len(app.Chan()) == 0` checks if a new event has arrived. There is no need to draw every intermediate state of the application if there is a new event. It is ok to draw the last state in the case when the user quickly types a lot of characters.

Inside `redrawAppState()` application windows must be redrawn. No redraws are required as long as the state of the application remains the same.

The `app.Sync()` should finalize the sequence of drawing calls. Last draw calls will wait forever in library buffers without `app.Sync()`.

# Drawing

A window is created to draw something to inform the user. The contents of the window may change from time to time.

To clear the previous contents of a window, call the `Clear()` method.

You can draw lines, solid rectangles, text strings or images. The element is drawn on top of the previous ones, keep the correct drawing order.

The font for drawing a text string must be opened before and destroyed after everything. Font attributes such as font family, height can be specified on opening. JSON with font parameters depends on the platform. The config file is a perfect place for font options like `{"family": "Sans", "style": "italic", "variant": "normal", "weight": "bold", "stretch": "condensed"}`.

The image to draw image must be opened before and destroyed after. Since an image takes up a lot of memory, destroy unused image as soon as possible.

To make the content visible, call the `Show()` method after the window's content is ready.

There is no need to touch the contents of the window if the drawing should be the same.

To change window position, call `Size()` method. This call does not change the contents of the window.

The created window is drawn on top of previous windows. To move any window on top, call the `Raise()` method. This call does not change the contents of the window.

See [examples folders](https://github.com/codeation/impress/blob/master/examples/) and [documentation](https://pkg.go.dev/github.com/codeation/impress).
