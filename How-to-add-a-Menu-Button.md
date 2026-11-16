## How to add a menu button

This section explains how to add menu buttons to the class.CollapsibleMenu in gui.py.

---

### Before reading

- THIS IS NOT A COPY PASTE SETUP
- Example text is shown in code blocks.
- {} denotes variables so you know where to enter values for yourself.
- This can be used to add any widget, but I am specifying menu buttons to load content into the central content section.
- I am a beginner, so if I am incorrect or misunderstanding symptoms, just tell me. I am open to learning.

---

## Adding the function and the button

Start by defining your function below the `__init__`. In our example we will display a table with PostgresTableModel.

### Step 1: Define your function

Call `display_inventory()` at the end of the function to display the information.

```python
def {list_pantry}(self):
    rows = [("item_name", "item_name", "item_name"), ("item_name", "item_name", "item_name"), ("item_name", "item_name", "item_name")]
    headers = ["Shelf_1", "Shelf_2", "Shelf_3"]

    self.display_inventory(rows, headers)
```

### Step 2: Create the menu button

Now we need to create menu buttons with a title {title} in `__init__`, below `self.menu`. Place them between the comments **# Start of menu** and **# End of menu**.

1. Define the title of your widget. We will use a QPushButton.

   ```python
   # Start of menu
   self.menu.{title} = QPushButton("{text_for_button}")
   ```

2. Add a `.connect` to call your previous command.

   ```python
   self.menu.{title}.clicked.connect(self.{list_pantry})
   ```

3. Finally, add the widget we created to the menu.

   ```python
   self.menu.addWidget(self.menu.{title})
   # End of menu
   ```

---

## Result
<img width="994" height="633" alt="prealpha_menu_example" src="https://github.com/user-attachments/assets/6d942dce-a1ef-4f21-a2b7-0e624e9c8986" />


**This should display a button in the menu that calls whatever you like to display.** This can be altered with any QWidget and combined to display content in the central layout.
