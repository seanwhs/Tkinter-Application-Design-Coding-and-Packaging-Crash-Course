# **Day 2 — Tkinter Labs & Exercises**

## **Lab Overview**

These exercises focus on **advanced widgets, menus, event handling**, and **packaging apps into executables**. Each exercise builds on the previous concepts from Day 1 to reinforce understanding and prepare learners to distribute their applications.

By the end of this lab, learners should be able to:

* Use Checkbuttons, Radiobuttons, Listboxes, and Text widgets.
* Create menus and toolbars.
* Bind keyboard and mouse events.
* Dynamically modify widget states.
* Package their Tkinter application into a standalone executable.

---

## **Exercise 1 — Checkbuttons and Radiobuttons**

**Objective:** Add Checkbuttons and Radiobuttons to your GUI.

**Steps:**

1. Create a new Python file `widgets_day2.py`.
2. Import Tkinter:

```python
import tkinter as tk
```

3. Create the main window:

```python
root = tk.Tk()
root.title("Advanced Widgets")
root.geometry("300x250")
```

4. Add **Checkbuttons**:

```python
chk_var1 = tk.IntVar()
chk_var2 = tk.IntVar()

chk1 = tk.Checkbutton(root, text="Option 1", variable=chk_var1)
chk2 = tk.Checkbutton(root, text="Option 2", variable=chk_var2)

chk1.pack()
chk2.pack()
```

5. Add **Radiobuttons**:

```python
radio_var = tk.StringVar(value="A")

r1 = tk.Radiobutton(root, text="Choice A", variable=radio_var, value="A")
r2 = tk.Radiobutton(root, text="Choice B", variable=radio_var, value="B")

r1.pack()
r2.pack()
```

**Challenge:** Display the selected Checkbuttons and Radiobuttons in a label when any change occurs.

---

## **Exercise 2 — Listbox with Scrollbar**

**Objective:** Create a Listbox with scroll functionality.

```python
listbox = tk.Listbox(root)
scrollbar = tk.Scrollbar(root, orient="vertical", command=listbox.yview)
listbox.config(yscrollcommand=scrollbar.set)

for item in ["Python", "Tkinter", "Widgets", "GUI", "Programming"]:
    listbox.insert(tk.END, item)

listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
```

**Challenge:** Add a button that prints the selected item(s) to the console.

---

## **Exercise 3 — Text Widget**

**Objective:** Capture multi-line input from the user.

```python
text_widget = tk.Text(root, height=5, width=30)
text_widget.pack()

def show_text():
    content = text_widget.get("1.0", tk.END).strip()
    print(f"User entered:\n{content}")

btn = tk.Button(root, text="Show Text", command=show_text)
btn.pack()
```

**Challenge:** Clear the Text widget after displaying content.

---

## **Exercise 4 — Menus**

**Objective:** Create a menu with basic commands.

```python
menu_bar = tk.Menu(root)

file_menu = tk.Menu(menu_bar, tearoff=0)
file_menu.add_command(label="New")
file_menu.add_command(label="Open")
file_menu.add_separator()
file_menu.add_command(label="Exit", command=root.quit)

menu_bar.add_cascade(label="File", menu=file_menu)
root.config(menu=menu_bar)
```

**Challenge:** Add a “Help → About” menu item that displays a message box.

---

## **Exercise 5 — Event Binding**

**Objective:** Bind keyboard and mouse events to functions.

```python
def key_pressed(event):
    print(f"Key pressed: {event.char}")

def mouse_clicked(event):
    print(f"Mouse clicked at: ({event.x}, {event.y})")

root.bind("<Key>", key_pressed)
root.bind("<Button-1>", mouse_clicked)
```

**Challenge:** Bind the “Enter” key to submit data from a Text or Entry widget.

---

## **Exercise 6 — Packaging Your App**

**Objective:** Convert your Tkinter application into an executable.

**Steps:**

1. Save your Python file, e.g., `widgets_day2.py`.
2. Open the terminal and navigate to the folder containing the script.
3. Run PyInstaller:

```bash
pyinstaller --onefile widgets_day2.py
```

4. Locate the executable in the `dist` folder.
5. Test the executable by double-clicking it.

**Challenge:** Add an icon to your executable:

```bash
pyinstaller --onefile --icon=myicon.ico widgets_day2.py
```

---

## **Complete Lab Solution**

```python
import tkinter as tk
from tkinter import messagebox

root = tk.Tk()
root.title("Day 2 Lab Solution")
root.geometry("400x400")

# Checkbuttons
chk_var1 = tk.IntVar()
chk_var2 = tk.IntVar()
chk1 = tk.Checkbutton(root, text="Option 1", variable=chk_var1)
chk2 = tk.Checkbutton(root, text="Option 2", variable=chk_var2)
chk1.pack()
chk2.pack()

# Radiobuttons
radio_var = tk.StringVar(value="A")
r1 = tk.Radiobutton(root, text="Choice A", variable=radio_var, value="A")
r2 = tk.Radiobutton(root, text="Choice B", variable=radio_var, value="B")
r1.pack()
r2.pack()

# Listbox with Scrollbar
listbox = tk.Listbox(root)
scrollbar = tk.Scrollbar(root, orient="vertical", command=listbox.yview)
listbox.config(yscrollcommand=scrollbar.set)
for item in ["Python", "Tkinter", "Widgets", "GUI", "Programming"]:
    listbox.insert(tk.END, item)
listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

# Text widget
text_widget = tk.Text(root, height=5, width=30)
text_widget.pack()

def show_text():
    content = text_widget.get("1.0", tk.END).strip()
    print(f"User entered:\n{content}")
    text_widget.delete("1.0", tk.END)

btn_text = tk.Button(root, text="Show Text", command=show_text)
btn_text.pack()

# Menu
menu_bar = tk.Menu(root)
file_menu = tk.Menu(menu_bar, tearoff=0)
file_menu.add_command(label="New")
file_menu.add_command(label="Open")
file_menu.add_separator()
file_menu.add_command(label="Exit", command=root.quit)
menu_bar.add_cascade(label="File", menu=file_menu)

help_menu = tk.Menu(menu_bar, tearoff=0)
def show_about():
    messagebox.showinfo("About", "Tkinter Day 2 Lab Solution")
help_menu.add_command(label="About", command=show_about)
menu_bar.add_cascade(label="Help", menu=help_menu)
root.config(menu=menu_bar)

# Event Binding
def key_pressed(event):
    print(f"Key pressed: {event.char}")
def mouse_clicked(event):
    print(f"Mouse clicked at: ({event.x}, {event.y})")

root.bind("<Key>", key_pressed)
root.bind("<Button-1>", mouse_clicked)

root.mainloop()
```

---

✅ **Outcome:**
Learners will have a **fully functional Tkinter application** that demonstrates advanced widgets, event handling, menus, and can be packaged into an executable.

---

