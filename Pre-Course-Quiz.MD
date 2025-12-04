# **Pre-Course Quiz — Tkinter Crash Course**

**Instructions:** Answer all questions. Some are multiple choice, some are short answer.

---

## **Section 1 — Python Basics**

**Q1:** Which of the following is the correct way to import Tkinter in Python 3?
a) `import Tkinter`
b) `import tkinter as tk`
c) `from Tkinter import *`
d) `from tkinter import Tkinter`

**Q2:** What does `len()` do in Python?
a) Returns the number of elements in a sequence
b) Converts a string to lowercase
c) Adds two numbers
d) Deletes a variable

**Q3:** Which of these is **NOT** a valid Python data type?
a) `int`
b) `str`
c) `float`
d) `char`

---

## **Section 2 — GUI Concepts**

**Q4:** What does GUI stand for?
a) General User Interface
b) Graphical User Interface
c) Graphic Utility Interface
d) General Utility Input

**Q5:** Which of these is a core component of GUI applications?
a) Widgets
b) Loops
c) Functions only
d) Terminal commands

**Q6:** True or False: In a GUI application, events are actions such as button clicks or key presses.

---

## **Section 3 — Tkinter Fundamentals**

**Q7:** Which Tkinter function is used to create the main application window?
a) `tk.Window()`
b) `tk.Tk()`
c) `tk.Main()`
d) `tk.Application()`

**Q8:** How do you start the Tkinter event loop so the window appears and responds to events?
a) `root.run()`
b) `root.start()`
c) `root.mainloop()`
d) `tk.loop()`

**Q9:** Which of these is **NOT** a Tkinter widget?
a) `Label`
b) `Button`
c) `Entry`
d) `Print`

**Q10:** True or False: You can mix `pack()` and `grid()` in the same parent container without issues.

---

## **Section 4 — Short Answer**

**Q11:** Write a one-line Python statement to create a button with the text `"Click Me"` using Tkinter.

**Q12:** Name two layout managers in Tkinter and briefly describe their purpose.

**Q13:** Explain the role of the `command` parameter in a Tkinter Button.

---

# **Answer Key**

**Section 1 — Python Basics**
Q1: **b** — `import tkinter as tk`
Q2: **a** — Returns the number of elements in a sequence
Q3: **d** — `char` is not a valid Python type (Python uses `str`)

**Section 2 — GUI Concepts**
Q4: **b** — Graphical User Interface
Q5: **a** — Widgets
Q6: **True** — Events are user actions like clicks or key presses

**Section 3 — Tkinter Fundamentals**
Q7: **b** — `tk.Tk()`
Q8: **c** — `root.mainloop()`
Q9: **d** — `Print` is not a Tkinter widget
Q10: **False** — Mixing `pack()` and `grid()` in the same container causes errors

**Section 4 — Short Answer**
Q11: Example:

```python
button = tk.Button(root, text="Click Me")
```

Q12: Examples:

* `pack()` — stacks widgets vertically or horizontally
* `grid()` — positions widgets in a table-like row/column layout
* `place()` — positions widgets at exact x/y coordinates (optional)

Q13: **Explanation:**
The `command` parameter links a function to the button so that the function executes when the button is clicked. For example:

```python
button = tk.Button(root, text="Click Me", command=my_function)
```

---

