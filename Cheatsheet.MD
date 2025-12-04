# **Tkinter Cheat Sheet — Quick Reference**

## **1. Setup & Main Window**

```python
import tkinter as tk
from tkinter import ttk

root = tk.Tk()              # Create main window
root.title("My App")        # Set window title
root.geometry("400x300")    # Set window size
root.mainloop()             # Start event loop
```

---

## **2. Core Widgets**

| Widget      | Usage                                    | Example                                                                                |
| ----------- | ---------------------------------------- | -------------------------------------------------------------------------------------- |
| Label       | Display text                             | `tk.Label(root, text="Hello").pack()`                                                  |
| Button      | Trigger actions                          | `tk.Button(root, text="Click", command=func).pack()`                                   |
| Entry       | Single-line input                        | `entry = tk.Entry(root); entry.pack()`                                                 |
| Text        | Multi-line input                         | `text = tk.Text(root, height=5, width=30); text.pack()`                                |
| Checkbutton | Select multiple options                  | `var = tk.IntVar(); tk.Checkbutton(root, text="Option", variable=var).pack()`          |
| Radiobutton | Select one option from many              | `var = tk.StringVar(); tk.Radiobutton(root, text="A", variable=var, value="A").pack()` |
| Listbox     | List of items, single/multiple selection | `listbox = tk.Listbox(root, selectmode=tk.MULTIPLE); listbox.pack()`                   |
| Scrollbar   | Add scroll to list or text widget        | `scroll = tk.Scrollbar(root, command=listbox.yview)`                                   |

---

## **3. ttk (Themed Widgets)**

```python
from tkinter import ttk

style = ttk.Style()
style.configure("TButton", font=("Helvetica", 12), padding=5)

ttk.Button(root, text="Click Me").pack()
ttk.Label(root, text="Styled Label").pack()
ttk.Entry(root).pack()
```

**Tip:** `ttk` widgets look modern and platform-consistent.

---

## **4. Layout Managers**

| Manager | Description                              | Example                                       |
| ------- | ---------------------------------------- | --------------------------------------------- |
| pack()  | Stack widgets vertically or horizontally | `label.pack(side=tk.TOP, padx=10, pady=10)`   |
| grid()  | Position widgets in rows and columns     | `label.grid(row=0, column=0, padx=5, pady=5)` |
| place() | Absolute positioning (x, y coordinates)  | `button.place(x=50, y=50)`                    |

**Tip:** Do **not** mix `pack()` and `grid()` in the same container.

---

## **5. Widget States & Configuration**

```python
button = tk.Button(root, text="Click Me")
button.pack()

button.config(state=tk.DISABLED)  # Disable
button.config(state=tk.NORMAL)    # Enable
button.config(text="New Text")    # Change text
button.config(bg="yellow", fg="blue")  # Change colors
```

---

## **6. Variables**

| Variable Type | Purpose              | Example                 |
| ------------- | -------------------- | ----------------------- |
| IntVar        | Store integer values | `var = tk.IntVar()`     |
| StringVar     | Store string values  | `var = tk.StringVar()`  |
| BooleanVar    | Store boolean values | `var = tk.BooleanVar()` |

**Usage:** Connect variable to widget to track state dynamically (Checkbutton, Radiobutton, Entry).

---

## **7. Event Handling**

```python
def on_key(event):
    print("Key pressed:", event.char)

def on_click(event):
    print("Mouse clicked at", event.x, event.y)

root.bind("<Key>", on_key)       # Keyboard
root.bind("<Button-1>", on_click)  # Left mouse click
```

**Common Event Codes:**

| Event        | Description       |
| ------------ | ----------------- |
| `<Key>`      | Any key pressed   |
| `<Return>`   | Enter key         |
| `<Button-1>` | Left mouse click  |
| `<Button-3>` | Right mouse click |
| `<Motion>`   | Mouse movement    |

---

## **8. Menus**

```python
menu_bar = tk.Menu(root)

file_menu = tk.Menu(menu_bar, tearoff=0)
file_menu.add_command(label="New")
file_menu.add_command(label="Exit", command=root.quit)
menu_bar.add_cascade(label="File", menu=file_menu)

root.config(menu=menu_bar)
```

**Tip:** `tearoff=0` removes the dashed line at the top.

---

## **9. Listbox & Selection**

```python
listbox = tk.Listbox(root, selectmode=tk.MULTIPLE)
for item in ["Python", "Tkinter", "GUI"]:
    listbox.insert(tk.END, item)
listbox.pack()

# Get selected items
selected_indices = listbox.curselection()
selected_items = [listbox.get(i) for i in selected_indices]
```

---

## **10. Text Widget Operations**

```python
text = tk.Text(root, height=5, width=30)
text.pack()

# Get content
content = text.get("1.0", tk.END).strip()

# Clear content
text.delete("1.0", tk.END)
```

---

## **11. Quick Tips**

* Use **functions** for modular callbacks.
* Test frequently: GUI changes are immediate.
* Use `.pack()` for quick layouts, `.grid()` for structured designs.
* For multi-widget apps, consider **frames** to organize sections.
* Remember: `root.mainloop()` is required to start the GUI.

---
