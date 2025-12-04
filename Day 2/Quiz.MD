# **Day 2 — Tkinter Quiz**

## **Section 1 — Multiple Choice & True/False**

**Instructions:** Choose the correct answer or mark True/False.

1. Which widget allows selection of multiple options at the same time?
   a) Radiobutton
   b) Checkbutton
   c) Entry
   d) Label

2. True or False: A `Radiobutton` group allows multiple selections.

3. Which Tkinter widget is used for multi-line text input?
   a) Entry
   b) Text
   c) Label
   d) Checkbutton

4. What does the `tearoff=0` option do in a Tkinter Menu?
   a) Prevents menu from being deleted
   b) Hides the dashed line at the top of a menu
   c) Makes menu items clickable
   d) Automatically closes menu

5. True or False: The `.bind()` method allows a widget to respond to keyboard and mouse events.

6. Which method retrieves text from a `Text` widget?
   a) `.get()`
   b) `.read()`
   c) `.get("1.0", tk.END)`
   d) `.text()`

7. True or False: You must manually install Tkinter to use it in Python 3.x.

8. Which PyInstaller command creates a single executable for a GUI application?
   a) `pyinstaller myapp.py`
   b) `pyinstaller --onefile --windowed myapp.py`
   c) `python pyinstaller myapp.py`
   d) `pyinstaller --console myapp.py`

---

## **Section 2 — Short Answer**

1. How do you disable a button widget dynamically?
2. Explain the difference between `Checkbutton` and `Radiobutton`.
3. How would you display the selected items from a `Listbox`?
4. Describe how you would create a simple “About” menu that shows a message box.
5. What are the steps to package a Python Tkinter application into an executable?

---


## **Answer Key — Day 2 Quiz**

**Multiple Choice & True/False**

1. **b) Checkbutton**
2. **False** — Only one Radiobutton in a group can be selected at a time.
3. **b) Text**
4. **b) Hides the dashed line at the top of a menu**
5. **True**
6. **c) .get("1.0", tk.END)**
7. **False** — Tkinter comes with Python 3.x by default.
8. **b) pyinstaller --onefile --windowed myapp.py**

**Short Answer Solutions**

1. Use `button.config(state=tk.DISABLED)` or `button.config(state=tk.NORMAL)` to toggle.
2. Checkbutton allows multiple selections; Radiobutton allows only one selection per group.
3. Use `listbox.curselection()` to get selected indexes and `listbox.get(index)` to retrieve items.
4. Create a `Help` menu and use `messagebox.showinfo("About", "Your text")` for the About item.
5. Steps:

   * Install PyInstaller (`pip install pyinstaller`)
   * Run `pyinstaller --onefile --windowed your_script.py`
   * Find the executable in the `dist` folder
   * Test the executable

---
