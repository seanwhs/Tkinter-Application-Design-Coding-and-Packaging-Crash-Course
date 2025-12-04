# **Day 2 — Tkinter Learner Guide**

**Topic:** Advanced Widgets, Menus, Event Handling, and Packaging

---

## **Introduction**

Welcome to **Day 2**! Today, we go beyond basic GUI elements and explore how to make your Tkinter applications **interactive, dynamic, and distributable**.

By the end of this session, you will be able to:

* Use advanced widgets: Checkbuttons, Radiobuttons, Listboxes, and Text widgets.
* Create menus and toolbar buttons.
* Bind keyboard and mouse events to functions.
* Dynamically update widget properties (enable/disable, text changes).
* Package your Tkinter app into a standalone executable.

---

## **Objectives**

After completing Day 2, learners should be able to:

1. Implement advanced Tkinter widgets and configure their properties.
2. Manage widget states and dynamically update content.
3. Create functional menus and toolbar commands.
4. Bind keyboard and mouse events to callback functions.
5. Package Python Tkinter scripts into an executable using **PyInstaller**.

---

## **1. Advanced Widgets**

### **Checkbutton**

Used for multiple selections.

```python
import tkinter as tk

root = tk.Tk()
root.title("Checkbutton Example")

var1 = tk.IntVar()
chk1 = tk.Checkbutton(root, text="Option 1", variable=var1)
chk1.pack()

root.mainloop()
```

*Tip:* `IntVar()` stores 0 (unchecked) or 1 (checked).

---

### **Radiobutton**

Used for single-choice selections.

```python
var2 = tk.StringVar(value="Option1")

r1 = tk.Radiobutton(root, text="Option 1", variable=var2, value="Option1")
r2 = tk.Radiobutton(root, text="Option 2", variable=var2, value="Option2")
r1.pack()
r2.pack()
```

*Tip:* Only one radiobutton in a group can be selected.

---

### **Listbox**

Displays multiple items; allows single or multiple selection.

```python
listbox = tk.Listbox(root, selectmode=tk.MULTIPLE)
listbox.insert(1, "Python")
listbox.insert(2, "Tkinter")
listbox.insert(3, "GUI")
listbox.pack()
```

*Tip:* Use `listbox.curselection()` to get selected indices.

---

### **Text Widget**

Multi-line text input.

```python
text = tk.Text(root, height=5, width=30)
text.pack()
```

*Tip:* Retrieve content with `text.get("1.0", tk.END)`.

---

## **2. Menus and Toolbars**

### **Basic Menu Example**

```python
menu = tk.Menu(root)
root.config(menu=menu)

file_menu = tk.Menu(menu, tearoff=0)
file_menu.add_command(label="New")
file_menu.add_command(label="Exit", command=root.quit)

menu.add_cascade(label="File", menu=file_menu)
```

*Tip:* `tearoff=0` removes the dashed line at the top.

---

### **Toolbar Example**

```python
toolbar = tk.Frame(root)
btn1 = tk.Button(toolbar, text="Save")
btn2 = tk.Button(toolbar, text="Open")
btn1.pack(side=tk.LEFT, padx=2)
btn2.pack(side=tk.LEFT, padx=2)
toolbar.pack(side=tk.TOP, fill=tk.X)
```

---

## **3. Event Handling**

### **Keyboard Events**

```python
def key_pressed(event):
    print(f"Key pressed: {event.char}")

root.bind("<Key>", key_pressed)
```

### **Mouse Click Events**

```python
def mouse_click(event):
    print(f"Mouse clicked at ({event.x}, {event.y})")

root.bind("<Button-1>", mouse_click)
```

*Tip:* Events can trigger updates, message boxes, or dynamic content changes.

---

## **4. Widget States and Dynamic Configuration**

```python
button = tk.Button(root, text="Click Me")
button.pack()

# Disable the button
button.config(state=tk.DISABLED)

# Enable the button
button.config(state=tk.NORMAL)

# Change text dynamically
button.config(text="Updated Text")
```

*Tip:* Use `.config()` to modify any widget property at runtime.

---

## **5. Packaging Tkinter Applications**

After building your app, you can create an executable using **PyInstaller**:

### **Step 1: Install PyInstaller**

```bash
pip install pyinstaller
```

### **Step 2: Package Your App**

```bash
pyinstaller --onefile your_app.py
```

* `--onefile` bundles everything into a single executable.
* The executable will appear in the `dist/` folder.

### **Step 3: Run the Executable**

* On Windows: double-click the `.exe` file.
* On Mac/Linux: run the executable from the terminal.

*Tip:* Include all resources (images, icons) by specifying `--add-data`:

```bash
pyinstaller --onefile --add-data "icon.png;." your_app.py
```

---

## **6. Lab Preview**

Today’s lab will cover:

1. Adding advanced widgets: Checkbuttons, Radiobuttons, Listboxes, Text widgets.
2. Creating menus and toolbar buttons.
3. Binding keyboard and mouse events.
4. Combining widgets into a functional GUI.
5. Packaging your GUI app into an executable.

---

## **Tips for Success**

* Test each widget and event binding individually.
* Experiment with widget properties (`bg`, `fg`, `font`, `state`).
* Use `.pack()` or `.grid()` consistently for layout.
* Keep code modular with separate functions for each action.
* Verify that the executable runs outside your IDE before distribution.

---

This **Learner Guide** prepares learners to **build, interact with, and distribute Tkinter applications**.

