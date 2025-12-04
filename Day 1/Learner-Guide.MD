# **Day 1 — Tkinter Learner Guide**

## **Overview**

Welcome to Day 1! Today, you will learn the basics of Tkinter and start building simple GUI applications. This guide will walk you step-by-step through hands-on exercises so you can immediately apply what you learn.

---

## **Learning Objectives**

By the end of this session, you will be able to:

1. Create a basic Tkinter window.
2. Add and configure common widgets: Label, Button, Entry, Text, Checkbutton, Radiobutton.
3. Arrange widgets using layout managers: `pack`, `grid`, `place`.
4. Handle user events with callbacks.
5. Apply simple styling with `ttk` widgets.

---

## **Setup Instructions**

1. **Ensure Python is installed:**

   ```bash
   python --version
   ```

   You should see Python 3.10+.

2. **Install Tkinter:**
   Tkinter is included with Python on most systems. You can check by running:

   ```bash
   python -m tkinter
   ```

   If a small window opens, Tkinter is installed correctly.

3. **Create a project folder:**

   ```bash
   mkdir tk_crash_course
   cd tk_crash_course
   ```

4. **Open your IDE/code editor** and create a new Python file:

   ```bash
   day1_app.py
   ```

---

## **Exercises**

### **Exercise 1 — Hello, Tkinter!**

1. Create a basic Tkinter window:

   ```python
   import tkinter as tk

   root = tk.Tk()
   root.title("Hello Tkinter")
   root.geometry("300x200")  # width x height
   root.mainloop()
   ```
2. Run the code. A window should appear with the title “Hello Tkinter”.

---

### **Exercise 2 — Adding a Label and Button**

1. Add a Label and Button widget:

   ```python
   import tkinter as tk

   def greet():
       label.config(text="Hello, Tkinter!")

   root = tk.Tk()
   root.title("Label & Button Example")
   root.geometry("300x200")

   label = tk.Label(root, text="Welcome!")
   label.pack(pady=10)

   button = tk.Button(root, text="Click Me", command=greet)
   button.pack(pady=10)

   root.mainloop()
   ```
2. Click the button to see the Label text change.

---

### **Exercise 3 — Entry Widget and User Input**

1. Create a simple form to take user input:

   ```python
   import tkinter as tk

   def show_input():
       user_text = entry.get()
       label.config(text=f"You entered: {user_text}")

   root = tk.Tk()
   root.title("Entry Example")
   root.geometry("300x200")

   entry = tk.Entry(root)
   entry.pack(pady=10)

   button = tk.Button(root, text="Submit", command=show_input)
   button.pack(pady=5)

   label = tk.Label(root, text="")
   label.pack(pady=10)

   root.mainloop()
   ```
2. Test by typing into the Entry field and clicking Submit.

---

### **Exercise 4 — Layout Managers**

1. Experiment with `pack`, `grid`, and `place`. Example with `grid`:

   ```python
   import tkinter as tk

   root = tk.Tk()
   root.title("Grid Layout")
   root.geometry("300x200")

   tk.Label(root, text="Name:").grid(row=0, column=0, padx=5, pady=5)
   tk.Entry(root).grid(row=0, column=1, padx=5, pady=5)

   tk.Label(root, text="Age:").grid(row=1, column=0, padx=5, pady=5)
   tk.Entry(root).grid(row=1, column=1, padx=5, pady=5)

   tk.Button(root, text="Submit").grid(row=2, column=0, columnspan=2, pady=10)

   root.mainloop()
   ```

---

### **Exercise 5 — Styling with ttk**

1. Import `ttk` and style buttons:

   ```python
   import tkinter as tk
   from tkinter import ttk

   root = tk.Tk()
   root.title("TTK Example")
   root.geometry("300x200")

   style = ttk.Style()
   style.configure("TButton", font=("Helvetica", 12), foreground="blue")

   ttk.Button(root, text="Styled Button").pack(pady=20)

   root.mainloop()
   ```

---

## **Tips for Success**

* Run your code frequently to catch errors early.
* Keep experimenting with widget options (`text`, `width`, `height`, `bg`, `fg`).
* Remember: layout managers (`pack`, `grid`, `place`) cannot always be mixed in the same container.
* Use functions to keep your code clean and reusable.

---

## **Next Steps**

* Try combining multiple widgets into a single window.
* Experiment with callbacks and dynamic updates.
* Prepare for Day 2, which will cover **Menus, Frames, Scrollbars, and more advanced GUI features**.

