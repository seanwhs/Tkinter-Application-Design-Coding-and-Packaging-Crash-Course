# **Day 1 — Tkinter Labs & Exercises**

## **Lab Overview**

These exercises are designed for learners to practice creating a basic GUI, adding widgets, handling events, and experimenting with layout managers. Each exercise builds on the previous one. Encourage learners to test changes and observe outcomes.

---

## **Exercise 1 — Hello, Tkinter!**

**Objective:** Create a basic Tkinter window.

**Steps:**

1. Open your IDE or text editor.
2. Create a new Python file called `hello_tk.py`.
3. Import Tkinter:

   ```python
   import tkinter as tk
   ```
4. Create the main window:

   ```python
   root = tk.Tk()
   root.title("Hello Tkinter")
   root.geometry("300x200")
   ```
5. Start the event loop:

   ```python
   root.mainloop()
   ```
6. Run the program and observe the window.

**Challenge:** Change the window title and size.

---

## **Exercise 2 — Add a Label and Button**

**Objective:** Add a label and a button with a callback.

**Steps:**

1. Create a label with the text `"Welcome to Tkinter!"`.
2. Create a button with the text `"Click Me"`.
3. Define a function that changes the label text when the button is clicked.
4. Pack the widgets using `.pack()`.
5. Run the program and test clicking the button.

**Hint:**

```python
def on_click():
    label.config(text="Button Clicked!")
```

---

## **Exercise 3 — Entry Widget**

**Objective:** Capture user input and display it.

**Steps:**

1. Add an `Entry` widget to accept user input.
2. Add a button labeled `"Submit"`.
3. When clicked, retrieve the text from the `Entry` and update a label with the input.
4. Run and test multiple inputs.

**Hint:**

```python
user_input = entry.get()
label.config(text=f"Hello, {user_input}!")
```

**Challenge:** Clear the entry after submission.

---

## **Exercise 4 — Layout Managers**

**Objective:** Arrange widgets using `pack`, `grid`, and `place`.

**Steps:**

1. Try arranging your label, entry, and button vertically using `.pack()`.
2. Change the layout using `.grid()`:

   * Place the label in row 0, column 0
   * Place the entry in row 1, column 0
   * Place the button in row 2, column 0
3. Experiment with `.place(x=50, y=50)` to position a button manually.

**Challenge:** Add padding (`padx`, `pady`) and see the difference.

---

## **Exercise 5 — Styling with ttk**

**Objective:** Apply basic styles using `ttk`.

**Steps:**

1. Import ttk:

   ```python
   from tkinter import ttk
   ```
2. Replace the Button with `ttk.Button` and the Label with `ttk.Label`.
3. Create a style object and modify the font, color, or padding.
4. Run the program and observe the changes.

**Example:**

```python
style = ttk.Style()
style.configure("TButton", font=("Helvetica", 12), padding=10)
```

**Challenge:** Explore different themes:

```python
print(ttk.Style().theme_names())
```

---

## **Optional Fun Exercise**

* Create a small “Login Window”:

  * Two labels: `Username`, `Password`
  * Two entry fields (use `show="*"` for password)
  * A submit button that prints the entered username and password to the console.

---

## **Trainer Notes**

* Circulate and check for errors in event callbacks or widget placement.
* Encourage experimentation with colors, fonts, and layout options.
* Remind learners to save their files often and run frequently to observe changes.

