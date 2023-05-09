# Frequently Asked Questions

In this chapter you find many issues, new users may face with.

<!--
Hi! Here @gucio321.
My idea for this page is to solve https://github.com/AllenDang/giu/issues/276
I'm going to group the questions in several categories to make it easier to find
appropiate one.

Template:

- for Category:

```
<details><summary>Category Description</summary>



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

---

**Q:** My app is refreshed only when I move my mouse type something, so my constantly changing Widgets doesn't work\
**A:** Giu implements Power Saving Mode. UI is not re-rendered if no event happens. To baypass
this, you need to call `giu.Update()` whenever you want to redraw UI.

---

**Q:** How to handle double-click event on any widget?\
**A:** To do this, you simply need to use [`EventHandler`](https://github.com/AllenDang/giu/wiki#event-handling)
```go
giu.Button("Double-click me"),
giu.Event().OnDClick(giu.MouseButtonLeft, func() {fmt.Println("I was double clicked!")}),
```

---

**Q:** How to use popups? I can't open them anyhow...\
**A:** Generally poups are being refactored. Some useful information you can find in
[this issue](https://github.com/AllenDang/giu/issues/565)

---

