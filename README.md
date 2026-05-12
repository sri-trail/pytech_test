Python Rush Assignments
This repository contains my solutions to the Python coding test.
Each assignment implements a rush(x, y) function that prints a character‑based square pattern directly to the terminal.

Repository Structure
Each assignment is placed in its own folder:

rush-1-1 Assignment 1

rush-1-2 Assignment 2

rush-1-3 Assignment 3

rush-1-4 Assignment 4

rush-1-5 Assignment 5

Each folder contains a single rush.py file with the required implementation.

Running the Tests
The evaluators will run their own main.py, but you can test locally by creating a simple test file such as:

Code
from rush import rush
rush(5, 3)
Or by using the provided test scripts (if included with the assignment):

Code
python rush1-1.py x y
python rush1-2.py x y
...
Replace x and y with the width and height.

 Requirements Followed

 
Only the print() function is used for output

Error handling prints "Invalid size" to stderr

No main() function included in the submitted files

No crashes, exceptions, or runtime errors

Clean and consistent folder structure

Each assignment isolated in its own directory