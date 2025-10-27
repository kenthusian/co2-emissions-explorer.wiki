The project is intentionally split into two Python files to separate concerns (a key software design principle):

main.py

This is the "frontend" of the application.

Its only job is to display the menu, get user input, and call the correct function from analysis.py.

It contains no Pandas or Numpy code.

analysis.py

This is the "backend" or "logic layer" of the application.

It contains all the Pandas and Numpy code.

It has functions for loading data, cleaning data, and performing all the calculations for the features listed above.