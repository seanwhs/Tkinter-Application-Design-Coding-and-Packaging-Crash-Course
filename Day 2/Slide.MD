# **Day 2 — Advanced Tkinter Widgets, Menus, and Event Handling**

---

## **Slide 1 — Title Slide**

**Title:** Day 2 — Advanced Tkinter Widgets, Menus, and Event Handling
**Subtitle:** Building Interactive GUIs
**Visual:** Screenshot of a multi-widget Tkinter window
**Presenter Notes:** Welcome back! Today we’ll explore more interactive and functional GUI elements.

---

## **Slide 2 — Objectives**

**Slide Content:**
By the end of Day 2, learners will be able to:

1. Use advanced widgets: `Checkbutton`, `Radiobutton`, `Listbox`, `Text`
2. Create menus and toolbars
3. Bind keyboard and mouse events
4. Dynamically update widget properties (enable/disable, change text, etc.)
5. Combine widgets into functional GUI applications

**Visual:** Diagram showing widgets feeding into a GUI window

---

## **Slide 3 — Advanced Widgets Overview**

**Slide Content:**

* **Checkbutton:** Multiple selections
* **Radiobutton:** Single-choice selection
* **Listbox:** Display items (single/multiple select)
* **Text:** Multi-line text input

**Visual:** Screenshot examples of each widget

---

## **Slide 4 — Checkbutton**

**Slide Content:**

* Tracks state using `IntVar()` or `BooleanVar()`
* Multiple options can be selected

```python
var1 = tk.IntVar()
chk1 = tk.Checkbutton(root, text="Option 1", variable=var1)
chk1.pack()
```

**Visual:** GUI with multiple checkbuttons
**Tip:** Use `var1.get()` to check selection

---

## **Slide 5 — Radiobutton**

**Slide Content:**

* Single selection among options
* Linked via `StringVar()`

```python
var2 = tk.StringVar(value="Option1")
r1 = tk.Radiobutton(root, text="Option 1", variable=var2, value="Option1")
r2 = tk.Radiobutton(root, text="Option 2", variable=var2, value="Option2")
r1.pack(); r2.pack()
```

**Visual:** GUI showing mutually exclusive options

---

## **Slide 6 — Listbox**

**Slide Content:**

* Displays a list of items
* Can allow single or multiple selections

```python
listbox = tk.Listbox(root, selectmode=tk.MULTIPLE)
listbox.insert(tk.END, "Python")
listbox.insert(tk.END, "Tkinter")
listbox.pack()
```

**Tip:** Use `listbox.curselection()` to get selected indices

---

## **Slide 7 — Text Widget**

**Slide Content:**

* Multi-line input area

```python
text = tk.Text(root, height=5, width=30)
text.pack()
content = text.get("1.0", tk.END)
```

**Tip:** Useful for notes, comments, or logs

---

## **Slide 8 — Menus and Toolbars**

**Slide Content:**

* Create `Menu` objects and submenus
* Use `add_cascade`, `add_command`, `tearoff=0`

```python
menu_bar = tk.Menu(root)
file_menu = tk.Menu(menu_bar, tearoff=0)
file_menu.add_command(label="Exit", command=root.quit)
menu_bar.add_cascade(label="File", menu=file_menu)
root.config(menu=menu_bar)
```

**Visual:** Screenshot of File menu in GUI

---

## **Slide 9 — Event Handling**

**Slide Content:**

* Bind keyboard and mouse events with `.bind()`

```python
def key_pressed(event):
    print(event.char)
root.bind("<Key>", key_pressed)
```

* Mouse clicks: `<Button-1>`, `<Button-3>`

```python
def mouse_click(event):
    print(event.x, event.y)
root.bind("<Button-1>", mouse_click)
```

---

## **Slide 10 — Widget States and Configuration**

**Slide Content:**

* Enable/Disable widgets dynamically
* Update text, colors, and properties at runtime

```python
button.config(state=tk.DISABLED)
button.config(text="Clicked!")
```

**Visual:** Before/after screenshots of button state change

---

## **Slide 11 — Combining Widgets**

**Slide Content:**

* Use Checkbuttons, Radiobuttons, Listbox, Text together
* Create interactive applications like:

  * To-Do List
  * Settings Window
  * Feedback Form

**Visual:** Screenshot of combined widgets in one window

---

## **Slide 12 — Lab Exercises**

**Slide Content:**

1. Add Checkbuttons and Radiobuttons
2. Create a Listbox with scroll
3. Implement a Text widget and display input
4. Build menus and submenus
5. Bind keyboard and mouse events

**Visual:** Table of exercises with expected outcomes

---

## **Slide 13 — Optional Fun Exercise**

**Slide Content:**

* Build a small GUI combining all learned widgets
* Add a menu to save inputs to a file
* Bind keyboard shortcuts for actions like clearing fields

---

## **Slide 14 — Tips & Best Practices**

**Slide Content:**

* Test widgets frequently
* Keep code modular with functions
* Experiment with states, text, colors
* Use `.bind()` for advanced interactivity

---

## **Slide 15 — Q&A / Wrap-Up**

**Slide Content:**

* Recap advanced widgets, menus, and events
* Discuss common issues (widgets not showing, events not firing)
* Preview next session or project implementation

**Visual:** Tkinter GUI collage or “Next Steps” icon

---

