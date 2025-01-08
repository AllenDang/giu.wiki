# Welcome to the giu wiki!

giu is a immediate mode gui framework. Immediate mode gui is a concept of "GUI widgets doesn't retain any internal state", as a oppsite concept of retain mode gui (Qt, WxWidget, etc...).

## Layout
giu uses a declerative layout system.

First of all, let's see `giu.Widget` interface.

```go
type Widget interface {
  Build()
}
```

It defines a single method named "Build", which will be used to create the widget.

And the second concept is `giu.Layout` which is a simple `[]giu.Widget`. It also implements the Widget interface and in it's Build method it will invoke `Build` method of all the widgets it contains.

So the layout system is very simple and easy to understand.

**Q:** How to place each element of a `giu.Layout` in a line?\
**A:** If you want to place multiple widgets one next to another in a same line, use `giu.Row` widget. 

With this system, if you want to create a part of UI dynamically, just create function returns `giu.Layout` or `giu.Widget`.

### Split Layout
To create live resizing split layout (horizontal or vertical), check [examples/splitter](https://github.com/AllenDang/giu/tree/master/examples/splitter).

![Split Layout Demo](https://raw.githubusercontent.com/AllenDang/giu/master/examples/splitter/SplitLayout.gif)

## Widgets
Most of the widgets are easy to understand by seeing it's function signature.

If you want to know more about how to use a specified widget, check [examples/widgets/](https://github.com/AllenDang/giu/tree/master/examples/widgets), it contains the usage of all widgets.

To create custom widget, check [examples/customwidget](https://github.com/AllenDang/giu/tree/master/examples/customwidget)

To create a custom widget which needs to maintain it's own state, check [ProgressIndicator](https://github.com/AllenDang/giu/blob/master/ProgressIndicator.go), here is the demo [examples/extrawidgets](https://github.com/AllenDang/giu/tree/master/examples/extrawidgets).

### ID

Another thing need to mention is the id of a interactable widget (button, InputText, selectable, etc...) should be unique. ID is a unique label, which generally every widget needs to be given. To see why it is important to give widgets unique IDs, lets run the following demo:
<details><summary>Quick code</summary>

```go
package main

import (
	"fmt"

	"github.com/AllenDang/giu"
)

func loop() {
	giu.SingleWindow().Layout(
		giu.Button("").OnClick(func() {
			fmt.Println("button 1 clicked")
		}).ID("ok"),
		giu.Button("").OnClick(func() {
			fmt.Println("button 2 clicked")
		}).ID("ok"), // <- this string is the same as the one above, lets see what happens
	)
}

func main() {
	giu.NewMasterWindow("Duplicated ID demo", 640, 480, 0).Run(loop)
}
```
</details>


By setting ID via "ID" method, enforce giu to set exactly as we pass. In the above example it is the same for both buttons. In current implementation it causes that on-click callback is not called for second button if it is clicked.

**Q:** So how to set widget's ID manually?\
**A:** Many widgets already implements `(*XYZWidget).ID(string)` method.

In many widgets its ID is equal to its label (e.g. for Buttons)

**Q:** But I want to have two buttons with the same label :confused: how to do this?\
**A:** ID (label) consists of two parts - visible and invisible separated by double hash ("##").
For example, "Button##1", will be rendered as "Button". "##Button1" will be rendered as "".

Since [v0.5.5](https://github.com/AllenDang/giu/releases/tag/v0.5.5) giu implements Automatic ID Generator.
It counts widget during rendering and adds unique number at the end of its ID. So if you create widgets in a normal way (e.g. by `giu.Button("name")` you don't need to worry about ID.

### Create widgets from loop
Use `giu.RangeBuilder`.

```go
layout := g.Layout{
    g.RangeBuilder("Buttons", []interface{}{"Button1", "Button2", "Button3"}, func(i int, v interface{}) g.Widget {
        str := v.(string)
        return g.Button(str, func() {
            fmt.Println(str, "is clicked")
        })
    })
}
```

## Event handling
To check key/mouse events against specified widget, place `giu.Event()` below the widget.

```go
// Create a button
giu.Button("Click Me")
// Place the event handling APIs right after the button to capture key/mouse events.
giu.Event().OnHover(func() {
    // Do event handling here. 
}).OnDoubleClick(func() {
    fmt.Println("Double cicked")
})
```

The tooltip and context menu works in the same way.

## Multi-thread handling

Since giu has a mechanism to only redraw the GUI when user events (keyboard/mouse) occurred, so if you update a variable in a goroutine, call `giu.Update()`
to inform GUI to redraw immediately.

Check [examples/update](https://github.com/AllenDang/giu/tree/master/examples/update)

## Dialog

### Messagebox
To use `giu.Msgbox`, you will need to embed giu.PrepareMsgbox in the end of the window layout.

```go
giu.SingleWindow().Layout(
  // You layout.
  giu.PrepareMsgbox(),
)
```

After that, you could invoke `giu.Msgbox` at anywhere to display a message box.

### Custom dialogs (Popup/PopupModal)
Use `giu.PopupModal` to build a custom dialog, and use `giu.OpenPopup` and `giu.CloseCurrentPopup` to control it. Here are some important informations about `PopupWidget` as well as `PopupModalWidget`:
- remember to open popup in the same level it is defined
- IsOpen should generally be only getter (changing respective variable's value will not cause popup open/close)
- there is a bypass code below: https://github.com/AllenDang/giu/issues/565#issuecomment-1279962476

### OS related dialogs
If you need OS related dialogs like OpenFileDialog, SaveDialog and etc, check [sqweek/dialog](https://github.com/sqweek/dialog), it provides cross platform dialogs.

## Drawing
Check [examples/canvas](https://github.com/AllenDang/giu/tree/master/examples/canvas) for usage.

## Font related
Check [examples/multiplefonts](https://github.com/AllenDang/giu/tree/master/examples/multiplefonts) for usage.

## Style related
Applying various styles allows you customize your application.
For full code take a look on [examples/setstyle](https://github.com/AllenDang/giu/tree/master/examples/multiplefonts).

GIU provides a special type of widget called `StyleSetter`. You put it as a normal widget in any layout.
Create it by calling `giu.Style()`. It creates factory-like object instance.
At any point (but only once) call `To(...)` method and specify layout which
style aplies to. You can also call `SetStyle` or `SetColor` methods with appropiate
ID and value.

### `SetStyle` VS `SetStyleFloat`
There are two types of `StyleVar`s:
- one represented by single float
- and second repreented by 2-dimensional Vec2 (simplified in giu as just width and height)

You can find out which variant you need to use in description of StyleVarID

## Deployment

### Build Windows executable from MacOS
1. Install mingw-w64.
`brew install mingw-w64`

2. Create a build script in your project's root, say `build_win.sh` like below, change the app icon path and *YourExeName*.
```sh
cat > YourExeName.rc << EOL
id ICON "./res/app_win.ico"
GLFW_ICON ICON "./res/app_win.ico"
EOL

x86_64-w64-mingw32-windres YourExeName.rc -O coff -o YourExeName.syso

GOOS=windows GOARCH=amd64 CGO_ENABLED=1 CC=x86_64-w64-mingw32-gcc CXX=x86_64-w64-mingw32-g++ HOST=x86_64-w64-mingw32 go build -ldflags "-s -w -H=windowsgui -extldflags=-static" -p 4 -v -o YourExeName.exe

rm YourExeName.syso
rm YourExeName.rc
```

3. Set `build_win.sh` to be executable.
```sh
chmod +x ./build_win.sh
```

4. Run `/.build_win.sh`.

### Build Windows executable from Linux

1. Install mingw64 gcc and g++
    - Fedora/Red Hat: `sudo dnf install mingw64-gcc-c++`
    - Debian/Ubuntu: `sudo apt install gcc-mingw-w64 g++-mingw-w64`
2. Run `go build` with proper environment variables:
```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=1 CC="x86_64-w64-mingw32-gcc" CXX="x86_64-w64-mingw32-g++" go build -o YourExeName.exe
```
You can also use zig instead of mingw:
```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=1 CC="zig cc -target x86_64-windows" CXX="zig c++ -target x86_64-windows" go build -o YourExeName.exe
```
