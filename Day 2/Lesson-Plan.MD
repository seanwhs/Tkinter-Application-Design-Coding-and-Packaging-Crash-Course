# **Day 2 — Tkinter Widgets, Menus, and Event Handling**

## **Full Lesson Plan (Instructor-Facing)**

---

## **1. Lesson Overview**

**Day Theme:** Advanced Tkinter Widgets, Menus, and Event Handling
**Duration:** ~6 hours including breaks
**Goal:** Learners will create interactive, multi-widget Tkinter applications using advanced widgets, menus, and event handling. By the end of Day 2, learners should be able to combine widgets and package functional GUIs.

---

## **2. Learning Outcomes**

By the end of Day 2, learners will be able to:

1. Add and configure advanced widgets: Checkbutton, Radiobutton, Listbox, Text widget.
2. Implement menus, submenus, and toolbars.
3. Handle keyboard and mouse events via `.bind()`.
4. Dynamically update widget states and properties (`text`, `state`, `bg`, `fg`).
5. Combine multiple widgets into a cohesive functional GUI.
6. Understand the workflow for packaging Tkinter applications (overview).

---

## **3. Required Materials**

* Python 3.10+
* Tkinter installed (comes with Python)
* IDE / text editor (VS Code, PyCharm, Thonny, IDLE)
* Day 1 project files as reference
* Day 2 learner guide, lab exercises, and cheat sheet

---

## **4. Lesson Structure (Timeline)**

### **09:00 – 09:15 (15 min) — Session 1: Day 1 Recap & Q&A**

* Review Day 1: windows, widgets, layout managers, event handling.
* Answer questions about common Day 1 challenges.

**Activities:**

* Quick demo: update Day 1 GUI to include an extra Entry field and Button.

---

### **09:15 – 10:00 (45 min) — Session 2: Advanced Widgets**

**Widgets:**

* **Checkbutton** — multiple selections
* **Radiobutton** — single choice
* **Listbox** — single/multi-selection
* **Text** — multi-line text input

**Activities:**

* Build small GUI that:

  * Has 2 Checkbuttons
  * 2 Radiobuttons
  * A Listbox with 5 items
  * A Text widget to enter multi-line text

**Trainer Notes:**

* Demonstrate `IntVar()`, `StringVar()`
* Show how to retrieve selected values with `.get()` and `.curselection()`
* Highlight differences between single and multiple selection

---

### **10:00 – 10:45 (45 min) — Session 3: Widget States & Dynamic Updates**

**Concepts:**

* Enable/disable widgets (`state=tk.DISABLED / tk.NORMAL`)
* Update text, background, foreground dynamically
* `.config()` usage

**Activities:**

* Add a “Disable Button” to toggle a widget
* Add a Label that updates based on Checkbutton selections

**Trainer Tip:**

* Emphasize the usefulness of modular functions for updates

---

### **10:45 – 11:00 — Break**

---

### **11:00 – 11:45 (45 min) — Session 4: Menus and Toolbars**

**Concepts:**

* `Menu` creation, `add_cascade`, `add_command`
* Submenus and separators
* Toolbar buttons (optional via `Frame` + `Button`)

**Activities:**

* Build “File” menu: New, Open, Exit
* Build “Help” menu: About (use `messagebox.showinfo`)
* Add toolbar buttons to trigger actions

**Trainer Tip:**

* Use `tearoff=0` for a cleaner menu
* Show linking menu commands to functions

---

### **11:45 – 12:30 (45 min) — Session 5: Event Handling**

**Concepts:**

* Keyboard events `<Key>` and `<Return>`
* Mouse events `<Button-1>`, `<Double-Button-1>`
* Binding events to callbacks using `.bind()`

**Activities:**

* Print key pressed to console
* Print mouse click position
* Bind “Enter” key to submit Text widget content

**Trainer Tip:**

* Explain the `event` object and its properties: `event.char`, `event.x`, `event.y`

---

### **12:30 – 13:30 — Lunch Break**

---

### **13:30 – 14:45 (75 min) — Session 6: Hands-on Lab**

**Lab Objectives:**

* Build a mini interactive GUI that:

  * Uses Checkbuttons, Radiobuttons, Listbox, Text widget
  * Has a menu and toolbar
  * Updates a Label dynamically based on user inputs
  * Responds to keyboard and mouse events

**Trainer Notes:**

* Walk learners through combining all widgets into one functional window
* Encourage use of functions for callbacks

---

### **14:45 – 15:15 (30 min) — Session 7: Optional Fun Exercise**

**Challenge:**

* Add a keyboard shortcut to clear all fields
* Save Text content to a file from a menu option
* Combine all widgets into a “Settings” window

---

### **15:15 – 15:30 (15 min) — Session 8: Recap & Q&A**

* Review advanced widgets, menus, and event binding
* Discuss best practices for modular GUI code
* Brief overview of packaging Tkinter applications (PyInstaller / cx_Freeze)

---

## **5. Instructor Guidance Notes**

### **Encourage Modular Coding**

* Suggest separate functions for:

  * Widget setup
  * Callback functions
  * Event handling

### **Live Coding**

* Build the lab project incrementally
* Demonstrate debugging common issues (widgets not displaying, events not firing)

### **Common Learner Issues**

1. Widgets not showing → missing `.pack()` / `.grid()`
2. Event functions not firing → incorrect `.bind()` syntax
3. Listbox selections → misunderstanding `curselection()` indexing
4. Variable values not updating → improper use of `IntVar` / `StringVar`

### **Pro Tips**

* Test GUI frequently during build
* Keep code clean and modular
* Use `.config()` to update widgets instead of creating new ones

---

## **6. Assessment / Competency Checkpoints**

**During Lab:**

* Can learner create Checkbuttons, Radiobuttons, Listbox, Text widget?
* Can they bind a keyboard or mouse event correctly?
* Can they update widgets dynamically?
* Can they create functional menus with commands?

**End-of-Day Indicators:**

* Learners have built a cohesive, interactive GUI
* They understand advanced widgets, events, and menus
* They can explain modular code structure for GUI applications

---

✅ **Day 2 Lesson Plan Complete**

