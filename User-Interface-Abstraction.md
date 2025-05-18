# Overview

The user interface abstraction serves as the middle layer between the actual user interface and the application logic.
It needs to be generic enough to be useful for any type of UI in any context that the application can provide.
In both simple and advanced input cases this may require callbacks to provide input validation and/or list population support.

This is a rough overview of these concepts with a view to develop such an abstraction for LifeLines

# Initialization and Termination

During application startup and shutdown, there should be a single UI initialization and termination routine.  This would do all the one-time setup and cleanup required to support the given UI.  This would include validation of any system properties (eg screen dimensions) and creating a top-level UI abstraction and properties object.

# Presentation

The current presentation of LifeLines is tied directly to the curses interface.  This makes it challenging to support other interfaces (eg Windows GUI) or things that weren't considered 30 years ago (cell phones and tablets).  The presentation abstraction be tied to concepts, with the realization that different UIs may choose to present data in different ways.

One such abstraction of the presentation could include:
* status (current task, current file, etc)
* help and error pop-ups (expected to be modal aka blocking until dismissed)
* main area (display of current file / record)
* menu (global options and current task options)

LifeLines has 6 different "screens" defined for different purposes (main menu, INDI edit, etc). These are switched by the display_screen() routine, which is basically a way of changing between styles of presentation (based on the chosen task).  Some elements may be common between presentation (eg, title/status bar) but others may change.  Different presentations include display_indi(), display_fam(), display_2indi(), display_2fam().

The display_status() function updates the status bar; how this is displayed is both UI- and presentation-dependent.

The menuset* and menuitem* functions currently provide an abstraction to menus and is a good example of how to abstract presentation from application and UI.  A menu is a "thing", and how the menu is output and input is obtained is left up to the UI.

# Input

The primary source of input in LifeLines is via the ask family of routines.  These are split up among a handful source files (ask.c, askgedc.c, askprogram.c, browse.c, screen.c) and currently are intertwined with various application logic based on context or validation.

These need to be teased apart to separate the actual type of input (integer, string, filename) from any validation that occurs on the input (integer range, valid filename, string interpreted as valid IND/FAM, etc.)  There is also the difference between "ask" (free-form input) and "choose" (from a list).  Callbacks from the UI abstraction routine could be used to validate the input.

Simple datatypes, free-form:
* integer (ask_for_int)
* string (ask_for_string, ask_for_string2)
* file (ask_for_input_file, ask_for_output_file)

Complex datatypes, free-form:
* INDI (ask_for_indi)
* FAM (ask_for_fam)

Simple datatypes, list input:
* choose_from_array
* choose_from_list

Complex datatypes, list input:
* choose_one_from_indiseq
* choose_list_from_indiseq
* choose_any_event

Other cases:
* launch editor for raw gedcom edit

With context and validation remove from the ask* logic, a set of generic interfaces can be developed that support all use cases.  The UI developer is then to free to implement that input method in the most appropriately way possible based on the UI.

Some routines exist today that combine UI and application logic for convenience; these would need to be split apart via simple refactoring, or via callbacks:

* choose_and_remove_family
* choose_and_remove_indi
* choose_and_remove_any_record
* choose_and_remove_spouse
* choose_and_remove_child

# Output

The primary set of output routines in LifeLines are the display* and show* set of routines, but many other UI and output parts are just part of the core application logic.

Output concepts (which vary between UIs) include:
* fixed screen size carved up into regions (title bar, status bar, primary display)
* variable screen elements configurable by user (overall window resizing, movement and arrangement of sub-windows)
* modal elements (aka pop-up windows) for various purposes (menu selections, information prompts, errors, help)
* menus (could be drop-downs in GUI windowing environments, pop-ups in windows character interfaces, or simply printed in line-by-line character interfaces)

Using the example of curses, each of these concepts would call the various curses interfaces used to draw windows, place text, and so on, based on what the presentation dictates.

There is a strong tie between the presentation layer and the output layer, so it will take some time to develop the right abstraction.  However, the key concept is that the application layer interfaces with the presentation layer, and the presentation layer interfaces with UI input/output.
