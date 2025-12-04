# **Day 1 — Tkinter Lab Solutions**

## **Exercise 1 — Hello, Tkinter!**

**Solution Code:**

```python
import tkinter as tk

# Create main window
root = tk.Tk()
root.title("Hello Tkinter")  # Change title as desired
root.geometry("300x200")     # Change size as desired

# Start Tkinter event loop
root.mainloop()
```

**Explanation:**

* `tk.Tk()` creates the main application window.
* `title()` sets the window title.
* `geometry()` sets the window size in width x height format.
* `mainloop()` keeps the window open and responsive.

---

## **Exercise 2 — Add a Label and Button**

**Solution Code:**

```python
import tkinter as tk

def on_click():
    label.config(text="Button Clicked!")

root = tk.Tk()
root.title("Label & Button")
root.geometry("300x200")

# Create widgets
label = tk.Label(root, text="Welcome to Tkinter!")
button = tk.Button(root, text="Click Me", command=on_click)

# Arrange widgets
label.pack(pady=20)
button.pack(pady=10)

root.mainloop()
```

**Explanation:**

* `Label` displays text.
* `Button` triggers `on_click()` when clicked.
* `.pack()` arranges widgets vertically by default.
* `pady` adds vertical spacing.

---

## **Exercise 3 — Entry Widget**

**Solution Code:**

```python
import tkinter as tk

def submit_name():
    user_input = entry.get()              # Get input from Entry
    output_label.config(text=f"Hello, {user_input}!")
    entry.delete(0, tk.END)               # Clear Entry after submission

root = tk.Tk()
root.title("Entry Widget Example")
root.geometry("300x200")

# Widgets
entry = tk.Entry(root, width=25)
submit_button = tk.Button(root, text="Submit", command=submit_name)
output_label = tk.Label(root, text="")

# Layout
entry.pack(pady=10)
submit_button.pack(pady=10)
output_label.pack(pady=10)

root.mainloop()
```

**Explanation:**

* `Entry.get()` retrieves the user input.
* `Label.config()` updates the text dynamically.
* `Entry.delete(0, tk.END)` clears the entry field for next input.

---

## **Exercise 4 — Layout Managers**

**Solution Code (grid example):**

```python
import tkinter as tk

def submit_name():
    name = entry.get()
    output_label.config(text=f"Hello, {name}!")

root = tk.Tk()
root.title("Layout Managers")
root.geometry("300x200")

# Widgets
label = tk.Label(root, text="Enter your name:")
entry = tk.Entry(root)
submit_button = tk.Button(root, text="Submit", command=submit_name)
output_label = tk.Label(root, text="")

# Layout using grid
label.grid(row=0, column=0, padx=10, pady=5, sticky="w")
entry.grid(row=1, column=0, padx=10, pady=5)
submit_button.grid(row=2, column=0, padx=10, pady=5)
output_label.grid(row=3, column=0, padx=10, pady=5)

root.mainloop()
```

**Explanation:**

* `grid()` allows precise placement using rows and columns.
* `padx` and `pady` add spacing around widgets.
* `sticky="w"` aligns widget to the left.
* `.place(x=50, y=50)` can be tested to see absolute positioning.

---

## **Exercise 5 — Styling with ttk**

**Solution Code:**

```python
import tkinter as tk
from tkinter import ttk

def submit_name():
    name = entry.get()
    output_label.config(text=f"Hello, {name}!")
    entry.delete(0, tk.END)

root = tk.Tk()
root.title("ttk Styling Example")
root.geometry("350x200")

# Style configuration
style = ttk.Style()
style.configure("TButton", font=("Helvetica", 12), padding=10)
style.configure("TLabel", font=("Arial", 10), padding=5)

# Widgets
label = ttk.Label(root, text="Enter your name:")
entry = ttk.Entry(root, width=25)
submit_button = ttk.Button(root, text="Submit", command=submit_name)
output_label = ttk.Label(root, text="")

# Layout
label.grid(row=0, column=0, padx=10, pady=5, sticky="w")
entry.grid(row=1, column=0, padx=10, pady=5)
submit_button.grid(row=2, column=0, padx=10, pady=5)
output_label.grid(row=3, column=0, padx=10, pady=5)

root.mainloop()
```

**Explanation:**

* `ttk.Style()` allows customization of fonts, padding, and themes.
* `ttk.Label` and `ttk.Button` replace `tk.Label` and `tk.Button` for a modern look.
* Learners can explore `ttk.Style().theme_names()` to switch themes.

---

## **Optional Fun Exercise — Login Window**

**Solution Code:**

```python
import tkinter as tk
from tkinter import ttk

def login():
    username = username_entry.get()
    password = password_entry.get()
    print(f"Username: {username}, Password: {password}")
    username_entry.delete(0, tk.END)
    password_entry.delete(0, tk.END)

root = tk.Tk()
root.title("Login Window")
root.geometry("300x200")

# Widgets
username_label = ttk.Label(root, text="Username:")
username_entry = ttk.Entry(root)
password_label = ttk.Label(root, text="Password:")
password_entry = ttk.Entry(root, show="*")
login_button = ttk.Button(root, text="Login", command=login)

# Layout
username_label.grid(row=0, column=0, padx=10, pady=5, sticky="w")
username_entry.grid(row=1, column=0, padx=10, pady=5)
password_label.grid(row=2, column=0, padx=10, pady=5, sticky="w")
password_entry.grid(row=3, column=0, padx=10, pady=5)
login_button.grid(row=4, column=0, padx=10, pady=10)

root.mainloop()
```

**Explanation:**

* Demonstrates multiple entries and button callbacks.
* `show="*"` masks the password input.
* Prints user input to console (simulating a login action).

---

This completes **Day 1 Lab Solutions**. These exercises give learners hands-on practice with:

* Creating windows
* Widgets (Label, Button, Entry)
* Layout managers (`pack`, `grid`, `place`)
* Styling with `ttk`
* Event handling and input retrieval

---
