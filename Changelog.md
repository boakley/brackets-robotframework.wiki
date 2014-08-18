# 0.9.6

* fixed a critical bug that caused brackets to lock up if you had a variable at the end of a line and then tried to delete the }


# 0.9.5

More improvements to code hinting, and a new shortcut:

* **Code hints now has basic support for variables** -- it will list all variables used in the current file.
* **Code hints now automatically pop up** in certain circumstances, rather than always requiring that you press control-space (for example, type *t at the start of a line to get a list of headings)
* **Code hints is now dynamic**, changing as you type additional characters
* **New shortcut "vv"** to automatically insert `${}`, move the cursor inside the curly braces, and open the code hints menu with a list of all variables used in the current file.
* **Code hinting now picks up local keywords** (keywords defined in the same file as test cases)

# 0.9.4

* This extension now includes **syntax highlighting for robot framework argument files** (with the .args extension). 
* **Hinting has been improved**

## Bugs fixed:
- #13, hinting on metadata
- #12, hinting on table headings
- #7,hinting in settings table

# 0.9.3

* **Quickdocs for keywords**. If you are running the [robotframework hub](https://github.com/boakley/robotframework-hub/wiki) you can get in-line keyword documentation. 
