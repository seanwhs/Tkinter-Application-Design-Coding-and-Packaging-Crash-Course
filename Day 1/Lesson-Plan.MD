# **Day 1 — Tkinter Application Design, Coding & Packaging Crash Course**

## **Full Lesson Plan (Instructor-Facing)**

---

## **1. Lesson Overview**

**Day Theme:** Foundations of Tkinter GUI Development
**Duration:** ~6 hours of teaching + breaks
**Goal:** Learners will understand GUI fundamentals and build functional Tkinter applications using core widgets, layout managers, events, and styling.

---

## **2. Learning Outcomes**

By the end of Day 1, learners will be able to:

1. Explain what Tkinter is and why it is used.
2. Create a Tkinter window (`Tk()`), set its title and geometry.
3. Add and configure core widgets:

   * Label
   * Button
   * Entry
   * Text
   * Checkbutton
   * Radiobutton
4. Handle simple events and callbacks.
5. Apply layout managers:

   * `pack`
   * `grid`
   * (Optional) `place`
6. Apply basic styling using `ttk`.
7. Build a small functional GUI combining multiple widgets.

---

## **3. Required Materials**

* Python 3.10+
* Editor (VS Code, PyCharm, Thonny, IDLE)
* Training files directory
* Projector / screen for live coding
* Day 1 learner guide + labs
* Internet optional

---

## **4. Lesson Structure (Timeline)**

### **09:00 – 09:30 (30 min) — Session 1: What is Tkinter? Setup & First Window**

**Topics:**

* What Tkinter is, its purpose
* Python GUI landscape (PyQt, Kivy, Tkinter)
* Running `python -m tkinter` to verify installation
* Creating first window

**Activities:**

* Demonstrate `tk.Tk()`, `.title()`, `.geometry()`
* Learners build `hello_tk.py`

**Talking Points:**

* Tkinter is included with Python
* `mainloop()` necessity

---

### **09:30 – 11:00 (90 min) — Session 2: Core Widgets & Layouts**

**Widgets to Cover:**

* Label
* Button
* Entry
* Text
* Checkbutton
* Radiobutton

**Layout Managers:**

* pack (vertical/horizontal stacking)
* grid (rows/columns)
* place (absolute positioning)

**Activities:**

* Add label + button
* Add Entry input and display
* Add multiple widgets
* Convert pack → grid layout

**Trainer Demo Ideas:**

* Change label text dynamically
* Create a simple login form
* Use `.grid(padx=10, pady=5)`

**Common Pitfalls to Highlight:**

* Mixing `pack` and `grid` in same container
* Forgetting `.pack()` or `.grid()`

---

### **11:00 – 11:15 — Break**

---

### **11:15 – 12:30 (75 min) — Session 3: Event Handling & Callbacks**

**Concepts:**

* `command=` for Button callbacks
* `.get()` for Entry / Text
* Updating widgets dynamically through `.config()`

**Activities:**

* Build a program that:

  * Accepts a name from Entry
  * Displays greeting in Label
  * Clears entry after submission

**Extended Challenge:**

* Add Checkbutton/Radiobutton and display selected options.

**Talking Points:**

* Functions should not include parentheses when passed to `command`
* StringVar / IntVar for widget state tracking

---

### **12:30 – 13:30 — Lunch Break**

---

### **13:30 – 15:00 (90 min) — Session 4: Advanced Intro Widgets & Styling with ttk**

**Widgets:**

* Listbox
* Scrollbar
* Treeview (optional)
* Messagebox

**Styling:**

* Using ttk
* `ttk.Style().theme_names()`
* Applying styles to `TButton`, `TLabel`, etc.

**Activities:**

* Build a Labeled Frame containing:

  * Label
  * Entry
  * Button
* Convert widgets to ttk versions

**Talking Points:**

* ttk uses native OS theming
* `.configure()` vs `.config()`

---

### **15:00 – 15:30 (30 min) — Session 5: Q&A, Recap, Practice Work**

**Recap Topics:**

* Creating windows
* Core widgets & layout
* Event handling
* ttk basics

**Exercises:**

* Build a simple form combining all widgets
* Save Day 1 project file for Day 2

**Homework:**

* Optional: Create a “Mini Contact Form” GUI

---

## **5. Instructor Guidance Notes**

### **Encourage Frequent Testing**

Tkinter feedback is immediate — learners should run code after each widget addition.

### **Use Live Coding**

Demonstrate building the UI as you explain concepts.

### **Walk the Room During Labs**

Common beginner errors:

* Wrong indentation
* Forgetting `.pack()`/`.grid()`
* Using parentheses on callback functions
* Typing `Tkinter` instead of `tkinter`

### **Keep Code Clean**

Introduce learners early to:

```python
def main():
    root = tk.Tk()
    ...
    root.mainloop()

if __name__ == "__main__":
    main()
```

### **Promote Experimentation**

Ask learners to try:

* Changing fonts
* Adding padding
* Changing window background

---

## **6. Assessment Checkpoints**

**Mini-Checks Throughout Day:**

* Can learner create a Tkinter window?
* Can they add a button and label?
* Can they retrieve input from an Entry?
* Can they arrange widgets using pack/grid?

**End-of-Day Competency Indicators:**

* Creates functional form with interactive elements
* Uses proper layout manager
* Demonstrates event handling
* Applies ttk styling

---

# **Day 1 Lesson Plan Completed ✔**

