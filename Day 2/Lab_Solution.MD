# **Day 2 — Tkinter Lab Solution & Packaging**

```python
import tkinter as tk
from tkinter import messagebox
from tkinter import ttk

# ------------------------------
# Main Window Setup
# ------------------------------
root = tk.Tk()
root.title("Day 2 Lab Solution")
root.geometry("500x500")

# ------------------------------
# Checkbuttons
# ------------------------------
chk_var1 = tk.IntVar()
chk_var2 = tk.IntVar()
chk1 = tk.Checkbutton(root, text="Option 1", variable=chk_var1)
chk2 = tk.Checkbutton(root, text="Option 2", variable=chk_var2)
chk1.pack()
chk2.pack()

# ------------------------------
# Radiobuttons
# ------------------------------
radio_var = tk.StringVar(value="A")
r1 = tk.Radiobutton(root, text="Choice A", variable=radio_var, value="A")
r2 = tk.Radiobutton(root, text="Choice B", variable=radio_var, value="B")
r1.pack()
r2.pack()

# ------------------------------
# Listbox with Scrollbar
# ------------------------------
listbox = tk.Listbox(root, selectmode=tk.MULTIPLE)
scrollbar = tk.Scrollbar(root, orient="vertical", command=listbox.yview)
listbox.config(yscrollcommand=scrollbar.set)
for item in ["Python", "Tkinter", "Widgets", "GUI", "Programming"]:
    listbox.insert(tk.END, item)
listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

# ------------------------------
# Text Widget
# ------------------------------
text_widget = tk.Text(root, height=5, width=40)
text_widget.pack()

def show_text():
    content = text_widget.get("1.0", tk.END).strip()
    print(f"User entered:\n{content}")
    text_widget.delete("1.0", tk.END)

btn_text = tk.Button(root, text="Show Text", command=show_text)
btn_text.pack()

# ------------------------------
# Menu Bar
# ------------------------------
menu_bar = tk.Menu(root)

# File Menu
file_menu = tk.Menu(menu_bar, tearoff=0)
file_menu.add_command(label="New")
file_menu.add_command(label="Open")
file_menu.add_separator()
file_menu.add_command(label="Exit", command=root.quit)
menu_bar.add_cascade(label="File", menu=file_menu)

# Help Menu
help_menu = tk.Menu(menu_bar, tearoff=0)
def show_about():
    messagebox.showinfo("About", "Tkinter Day 2 Lab Solution")
help_menu.add_command(label="About", command=show_about)
menu_bar.add_cascade(label="Help", menu=help_menu)

root.config(menu=menu_bar)

# ------------------------------
# Event Binding
# ------------------------------
def key_pressed(event):
    print(f"Key pressed: {event.char}")

def mouse_clicked(event):
    print(f"Mouse clicked at: ({event.x}, {event.y})")

root.bind("<Key>", key_pressed)
root.bind("<Button-1>", mouse_clicked)

# ------------------------------
# Dynamic Button State Example
# ------------------------------
btn_dynamic = tk.Button(root, text="Disable Me")
btn_dynamic.pack()

def toggle_button():
    if btn_dynamic['state'] == tk.NORMAL:
        btn_dynamic.config(state=tk.DISABLED, text="Disabled")
    else:
        btn_dynamic.config(state=tk.NORMAL, text="Enabled")

btn_toggle = tk.Button(root, text="Toggle Button State", command=toggle_button)
btn_toggle.pack()

# ------------------------------
# Run Main Loop
# ------------------------------
root.mainloop()
```

---

## **Packaging Instructions Using PyInstaller**

1. **Install PyInstaller** (if not installed):

```bash
pip install pyinstaller
```

2. **Create Executable**:

```bash
pyinstaller --onefile --windowed day2_lab.py
```

* `--onefile` creates a single executable file.
* `--windowed` hides the console window for GUI apps.

3. **Optional: Add an Icon**:

```bash
pyinstaller --onefile --windowed --icon=myicon.ico day2_lab.py
```

4. **Locate Executable**:

* After PyInstaller runs, the executable will be in the `dist` folder.

5. **Test**:

* Run the executable to verify all widgets, menus, and events work as expected.

---

This solution ensures learners can:

* Interact with **advanced widgets**: Checkbuttons, Radiobuttons, Listbox, Text
* Use **menus** and **toolbars**
* Bind **keyboard** and **mouse events**
* Dynamically **change widget states**
* Package their app into a **standalone executable**

---
