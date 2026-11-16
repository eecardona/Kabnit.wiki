This section will explain how to add Menu buttons to the class.CollapsibleMenu in gui.py.

BEFORE READING. 
- I will use > to denote example text
- I will use {} to denote variables so you know where to enter values for yourself
- This can be used to add any widget but I am specifying menu buttons to load content into the central content section
- I am a beginner so if I am incorrect or misunderstanding symptoms just tell me I am open to learning.

Start by defining your function below the __init__. We will use displaying a table with PostgresTableModel for an example

>def {list_pantry}(self):
>    rows = [("item_name","item_name", "item_name"), ("item_name","item_name", "item_name"), ("item_name","item_name", "item_name")]
>    headers = ["Shelf_1", "Shelf_2", "Shelf_3"]

Call display_inventory() to display information at end of function
>    self.display_inventory(rows, headers)

Now we need to create menu buttons with a title {title} in __init__ below self.menu. denoted with comments '# Start of menu' and '# End of menu'

Define the title of your widget (We will use a QPushButton)
># Start of menu
>self.menu.{title} = QPushButton("{text_for_button}")

Add a .connect to call your previous command
>self.menu.{title}.clicked.connect(self.{list_pantry})

Finally add the widget we created to the menu
>self.menu.addWidget(self.menu.{title})
>End of menu

This should display a Button in the menu to call whatever you like to the display. This can be altered with any QWidget and combined to display content in the central layout.