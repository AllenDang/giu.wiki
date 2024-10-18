# Frequently Asked Questions

In this chapter you find many issues, new users may face with.

<!--
Hi! Here @gucio321.
My idea for this page is to solve https://github.com/AllenDang/giu/issues/276
I'm going to group the questions in several categories to make it easier to find
appropiate one.

Template:

- for Category:

```y5y in vim to copy
<details><summary><h2>Category Description</h2></summary>



</details>
```

- for Question:

```(y5y in vim to copy)
**Q:** Question text\
**A:** answer

---

```
-->

Work in progress! Feel free to post any suggestions in [this issue](https://github.com/AllenDang/giu/issues/276)

<details><summary><h2>Building</h2></summary>

**Q:** I see `build constraints exclude all Go files in <some cimgui-go path>` when trying to build.\
**A:** Check the following:
1. ensure you have CGO enabled (`CGO_ENABLE=1`). Also make sure you have C/C++ compilers installed.
2. there was a [bug](https://github.com/AllenDang/giu/issues/859) for giu versions prior to v0.9.0. If your project requires giu <= v0.8.x and cimgui-go >= v1.0.0, you will experience this error.
Upgrade giu to v0.9.0 or later to fix this issue.

---

</details>

<details><summary><h2>Master Window</h2></summary>

**Q:** What is Master Window (`giu.MasterWindow`)?\
**A:** Master Window is a native application window in you OS.This is hosted (currently)
by [GLFW](https://github.com/go-gl/glfw). Master window is a workspace for imgui windows created by giu.

---

**Q:** Is there a way to open two (or more) Master Windows?\
**A:** No. Current implementation does not allow to have more than one native windows in paralel.
You can however have many imgui windows.

---

**Q:** What is Run function?\
**A:** It is the most important method of "MasterWindow".
You use this to specify, which function should be treated as loop function.

---

**Q:** So what is the `loop` function?\
**A:** This function is responsible for doing everything about imgui.
Its may task is to draw widgets that will be visible in MasterWindow.
For more details, refer to [examples](https://github.com/AllenDang/giu/blob/master/examples)

---

**Q:** How to close Master Window from code?\
**A:** There is `(*MasterWindow).Close()` method. You can also use `(*MasterWindow).SetShouldClose(true)`

---

**Q:** How to use `(*MasterWindow).SetCloseCallback`?\
**A:** Use it before calling `Run`. `func() bool` argument, is a callback
called, whnever window needs to be closed (by user of via SetShouldClose).
Return value of this callback says, whether the window really should be closed.
If `false` is returned, window remains opened.

---

**Q:** My app is refreshed only when I move my mouse or type something, so my constantly changing Widgets doesn't work\
**A:** Giu implements Power Saving Mode. UI is not re-rendered if no event happens. To baypass
this, you need to call `giu.Update()` whenever you want to redraw UI.

---

</details>

<details><summary><h2>Windows</h2></summary>

**Q:** What is a Window?\
**A:** Window is a place where widgets are actually rendered.
Windows are placed inside of MasterWindow.

---

**Q:** What are the types of Windows?\
**A:** [Dear ImGui](https://github.com/ocornut/imgui) has 3 types of windows:
- Window - couldb be moved around workspace. You can have as many Windows as you wish.
- Popup - is a special kind of window. It appears only when some specified action happens (e.g. Tooltip)
- Popup Modal - when this window appears, everything else becomes grayed as long as it is open. (e.g. Yes/No dialog)

GIU separates one more window type:
- Single Window - covers whole workspace. May be used as an alternative to many Windows in simple apps.

---

**Q:** How to use popups? I can't open them anyhow...\
**A:** Generally poups are being refactored. Some useful information you can find in
[this issue](https://github.com/AllenDang/giu/issues/565)

---

</details>

<details><summary><h2>General/Widgets</h2></summary>

**Q:** What is Widget?\
**A:** Widget is a single unit of GIU system. It usually represens a single item (like button, text field)
or some more complex structure (like SplitLayout or Date Picker)
Refer to [wiki](https://github.com/AllenDang/giu/wiki#widgets).

---

**Q:** What is Layout?\
**A:** Layout is a group of Widgets. Technically it is a widget too.

---

**Q:** How to handle double-click event on any widget?\
**A:** To do this, you simply need to use [`EventHandler`](https://github.com/AllenDang/giu/wiki#event-handling)
```go
giu.Button("Double-click me"),
giu.Event().OnDClick(giu.MouseButtonLeft, func() {fmt.Println("I was double clicked!")}),
```

---

**Q:** Is it possible to wrap text in the `InputTextMultilineWidget`? \
**A:** Unfortunately, there is no such a way implemented in `giu` yet.
However there is a code written by [@rasteric](https://github.com/rasteric) postend
[here](https://github.com/AllenDang/giu/issues/434#issuecomment-1321222023). You can implement
it in your project!

---

**Q:** Whats the difference between `MenuBar` and `MainMenuBar`? \
**A:** You use `MainMenuBar` with a standard setup when you use multiple `WindowWidgets`.
However if you use `SingleWindow` and you want a menubar, you should use
`SingleWiowWithMenuBar` and `MenuBar`.

<details><summary>Check out this code</summary>

```go
package main

import "github.com/AllenDang/giu"

var singleWindow bool

func menubarLayout() giu.Widget {
	return giu.Layout{
		giu.Menu("File").Layout(
			giu.MenuItem("Save"),
		),
	}
}

func loop() {
	if singleWindow {
		giu.SingleWindowWithMenuBar().Layout(
			giu.MenuBar().Layout(menubarLayout()),
			giu.Checkbox("Show single window", &singleWindow),
		)
	} else {
		giu.MainMenuBar().Layout(
			menubarLayout(),
		).Build()
		giu.Window("Window 1").Layout(
			giu.Label("I am a window 1"),
		)
		giu.Window("Window 2").Layout(
			giu.Label("I am a window 2"),
			giu.Checkbox("Show single window", &singleWindow),
		)
	}
}

func main() {
	wnd := giu.NewMasterWindow("Menubar usage", 640, 480, 0)
	wnd.Run(loop)
}
```

</details>

---

</details>

