# **Day 1 — Tkinter Application Design, Coding, and Packaging**

---

## **Slide 1 — Title Slide**

**Title:** Day 1 — Tkinter Application Design, Coding, and Packaging
**Subtitle:** Crash Course in Python GUI Development
**Visual:** Tkinter logo or a screenshot of a simple Tkinter window
**Presenter Notes:** Welcome learners, explain the course scope

---

## **Slide 2 — Objectives**

**Slide Content:**
By the end of Day 1, you will be able to:

1. Understand Tkinter and its uses
2. Set up Python for GUI development
3. Add basic widgets: `Label`, `Button`, `Entry`, `Text`
4. Arrange widgets using `pack`, `grid`, `place`
5. Handle user interactions with callbacks
6. Apply simple styling with `ttk`

**Visual:** Table with widget icons or screenshots

---

## **Slide 3 — Why Tkinter?**

**Slide Content:**

* Standard GUI library for Python
* Cross-platform (Windows, Mac, Linux)
* Lightweight and easy to learn
* Integrated with Python, no extra install needed

**Visual:** Diagram comparing Tkinter to PyQt and Kivy

---

## **Slide 4 — Environment Setup**

**Slide Content:**

* Python 3.10+ installed
* IDE/Text Editor (VS Code, PyCharm, Thonny)
* Verify Tkinter:

```bash
python -m tkinter
```

**Visual:** Screenshot of Python version check

---

## **Slide 5 — Core Widgets**

**Slide Content:**

* **Label** — display text/images
* **Button** — triggers actions
* **Entry** — single-line user input
* **Text** — multi-line input
* **Checkbutton / Radiobutton** — selections

**Visual:** Screenshots or code snippets of each widget

---

## **Slide 6 — Layout Managers**

**Slide Content:**

* **pack()** — vertical/horizontal stacking
* **grid()** — row/column placement
* **place()** — absolute positioning

**Visual:** Diagrams showing layout behavior

---

## **Slide 7 — Event Handling**

**Slide Content:**

* Widgets can trigger functions via `command=`
* Keyboard and mouse events using `.bind()`
* Example:

```python
def on_click():
    print("Button clicked!")
button = tk.Button(root, text="Click Me", command=on_click)
```

**Visual:** Flow diagram showing event -> callback

---

## **Slide 8 — Styling with ttk**

**Slide Content:**

* `ttk.Style()` for modern look
* Customize fonts, colors, padding
* Examples: `ttk.Label`, `ttk.Button`

**Visual:** Before/after styling screenshots

---

## **Slide 9 — Sample Code: Hello Tkinter**

```python
import tkinter as tk

root = tk.Tk()
root.title("Hello Tkinter")
root.geometry("300x200")

label = tk.Label(root, text="Welcome!")
label.pack()

root.mainloop()
```

**Visual:** Screenshot of resulting window

---

## **Slide 10 — Lab Exercises**

**Slide Content:**

* **Exercise 1:** Hello Tkinter window
* **Exercise 2:** Add Label + Button
* **Exercise 3:** Entry widget for input
* **Exercise 4:** Try different layout managers
* **Exercise 5:** Apply ttk styling

**Visual:** Table with exercise names and expected outcome

---

## **Slide 11 — Tips & Best Practices**

**Slide Content:**

* Start small; build one widget at a time
* Experiment with layouts (`pack`, `grid`, `place`)
* Modularize your code using functions/classes
* Save and test often

**Visual:** Icon set showing “save,” “code,” “test,” “repeat”

---

## **Slide 12 — Homework / Practice**

**Slide Content:**

* Combine multiple widgets in a single window
* Explore layout managers and styling
* Optional: Build a small login form

**Visual:** Screenshot mockup of login form

---

## **Slide 13 — Q&A / Wrap-Up**

**Slide Content:**

* Recap objectives
* Answer any questions
* Preview Day 2: Advanced Widgets, Menus, Event Handling

**Visual:** Tkinter GUI collage or “Next Up” icon

---
