# UI widgets

## Concept
The UI widgets are building blocks of the application. They have a consistent look and feel across the application.

### Goals
1. Provide a consistent look and feel
2. Take advantage of user's previous experience by familiar looking elements

### Size and spacing
1. The widgets should be touch friendly, with a touch target of minimum **49px**.
2. The widgets on a page should have a consistent spacing, possibly **1em**.

## Available widgets
There are various pre-built widgets available for use.

### Buttons
Buttons can be added with `.button`, `button`, `input[type=button]` and `input[type=submit]`

Buttons can represent various states, `.secondary`, `.disabled`, `.working`.

Text on a button should always be a verb representing the action to be performed when clicked.

In case of multiple choices being provided to the user, for example "Save" and "Cancel", the button representing the desired action should be the primary one, and all others should be secondary buttons with the class `.secondary`.

### Entry
Entry widgets can be added with `.entry` (basic styling) and `input`.

Entry widgets can represent different states, `.disabled` and `.error` (e.g.- for invalid input).

Entries are to be used when text input from the user is required.