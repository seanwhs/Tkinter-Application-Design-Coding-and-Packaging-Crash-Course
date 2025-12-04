# **Day 1 — Tkinter Quiz**

**Instructions:** Choose the correct answer, fill in the blank, or answer briefly. This quiz checks understanding of basic Tkinter concepts, widgets, and layout managers.

---

## **Section 1 — Multiple Choice**

1. Which of the following is used to create the main window in Tkinter?
   a) `Tk()`
   b) `Window()`
   c) `App()`
   d) `MainWindow()`

2. What method starts the Tkinter event loop?
   a) `start()`
   b) `loop()`
   c) `mainloop()`
   d) `run()`

3. Which widget is used to accept single-line user input?
   a) `Label`
   b) `Button`
   c) `Entry`
   d) `Text`

4. Which Tkinter module provides themed widgets?
   a) `tkinter.theme`
   b) `ttk`
   c) `tk`
   d) `tkinter.style`

5. Which layout manager allows you to specify row and column positions?
   a) `pack()`
   b) `grid()`
   c) `place()`
   d) `layout()`

---

## **Section 2 — True / False**

6. T/F: The `.pack()` layout manager arranges widgets in a specified grid.

7. T/F: `ttk.Button` can be styled differently from the standard `tk.Button`.

8. T/F: The `Entry` widget can hide input characters (e.g., for passwords) using the `show` parameter.

---

## **Section 3 — Fill in the Blank**

9. To change the text of a label dynamically, you can use the `______` method.

10. The function that responds when a button is clicked is called a ______.

---

## **Section 4 — Short Answer**

11. Describe the difference between `pack()`, `grid()`, and `place()` layout managers.

12. Name two widgets you would use to get user input and display output in a Tkinter app.

---

## **Answer Key — Day 1 Quiz**

**Multiple Choice:**

1. a) `Tk()`
2. c) `mainloop()`
3. c) `Entry`
4. b) `ttk`
5. b) `grid()`

**True / False:**
6. False — `pack()` arranges widgets vertically or horizontally; `grid()` specifies row/column.
7. True
8. True

**Fill in the Blank:**
9. `config()` or `configure()`
10. Callback function (or event handler)

**Short Answer:**
11. `pack()` arranges widgets sequentially (top/bottom/left/right), `grid()` arranges in a table-like structure (rows and columns), and `place()` positions widgets at exact coordinates.
12. Examples: `Entry` for input, `Label` for output (others acceptable: `Text`, `ttk.Label`, etc.)

---
