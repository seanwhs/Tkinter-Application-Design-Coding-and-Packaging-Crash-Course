# **Post-Course Quiz — Tkinter Crash Course (Day 1 & Day 2)**

**Instructions:** Answer all questions. Mix of multiple choice, True/False, and short answer.

---

## **Section 1 — Python & Tkinter Basics**

**Q1:** Which of the following statements correctly creates a Tkinter main window?
a) `root = tk.Window()`
b) `root = tk.Tk()`
c) `root = tk.Application()`
d) `root = Tkinter.Tk()`

**Q2:** What is the purpose of `root.mainloop()`?
a) Initializes Python
b) Starts the GUI event loop
c) Closes the application
d) Imports Tkinter

**Q3:** True or False: The `ttk` module provides themed widgets with modern styles.

---

## **Section 2 — Widgets & Layouts**

**Q4:** Which widget is used for single-line text input?
a) `Text`
b) `Entry`
c) `Label`
d) `Button`

**Q5:** Which layout manager allows exact positioning using coordinates?
a) `pack()`
b) `grid()`
c) `place()`
d) `align()`

**Q6:** You want multiple buttons stacked vertically. Which layout manager is simplest?

**Q7:** True or False: Mixing `pack()` and `grid()` in the same parent container is recommended.

---

## **Section 3 — Advanced Widgets (Day 2)**

**Q8:** Which widget allows selecting **multiple items** from a list?
a) `Entry`
b) `Listbox` with `selectmode=tk.MULTIPLE`
c) `Radiobutton`
d) `Checkbutton`

**Q9:** Which widget allows the user to select **one option** from several?
a) `Label`
b) `Button`
c) `Radiobutton`
d) `Text`

**Q10:** What does `IntVar()` or `StringVar()` do in Tkinter?

**Q11:** True or False: You can dynamically enable, disable, or change the text of a Button after creation.

---

## **Section 4 — Menus and Event Handling**

**Q12:** Which Tkinter widget is used to create a menu bar?
a) `Menu`
b) `Toolbar`
c) `Frame`
d) `Listbox`

**Q13:** How do you bind a function to a key press event?
a) `root.bind("<Key>", function)`
b) `root.command("<Key>", function)`
c) `root.event("<Key>", function)`
d) `root.keybind(function)`

**Q14:** True or False: `<Button-1>` represents a left mouse click event.

---

## **Section 5 — Short Answer / Coding**

**Q15:** Write a Tkinter snippet to create a Checkbutton labeled `"Subscribe"` using `IntVar()`.

**Q16:** Write a function `on_click()` and link it to a Button so that when the button is clicked, it prints `"Clicked!"`.

**Q17:** Name **two widgets** that allow multi-line text input.

**Q18:** How would you get the selected item(s) from a `Listbox` widget?

---

# **Answer Key — Post-Course Quiz**

**Section 1 — Python & Tkinter Basics**
Q1: **b** — `root = tk.Tk()`
Q2: **b** — Starts the GUI event loop
Q3: **True**

**Section 2 — Widgets & Layouts**
Q4: **b** — `Entry`
Q5: **c** — `place()`
Q6: **pack()`** is simplest
Q7: **False**

**Section 3 — Advanced Widgets (Day 2)**
Q8: **b** — `Listbox` with `selectmode=tk.MULTIPLE`
Q9: **c** — `Radiobutton`
Q10: **Explanation:** `IntVar()` and `StringVar()` are variable classes that track the state or value of widgets. They allow widgets to update dynamically and share values.
Q11: **True**

**Section 4 — Menus and Event Handling**
Q12: **a** — `Menu`
Q13: **a** — `root.bind("<Key>", function)`
Q14: **True**

**Section 5 — Short Answer / Coding**

Q15 Example:

```python
var = tk.IntVar()
chk = tk.Checkbutton(root, text="Subscribe", variable=var)
chk.pack()
```

Q16 Example:

```python
def on_click():
    print("Clicked!")

btn = tk.Button(root, text="Click Me", command=on_click)
btn.pack()
```

Q17: **Text**, **Entry (with height>1)** (Text is primary multi-line)

Q18 Example:

```python
selected_indices = listbox.curselection()
selected_items = [listbox.get(i) for i in selected_indices]
```

---
