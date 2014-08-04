# User Interface
For consistency, available prebuilt widgets should be used.

## Concept
The UI widgets are building blocks of the application. They have a consistent look and feel across the application.

### Goals
1. Provide a consistent look and feel
2. Take advantage of user's previous experience by familiar looking elements

### Size and spacing
1. The widgets should be touch friendly, with a touch target of minimum **49px**.
2. The widgets on a page should have a consistent spacing, possibly **1em**.

# Working with stylesheets
We use SASS preprocessor for writing our stylesheets. While working with the stylesheets, following conventions should be followed,

## Coding style
* Use 4 spaces indent as spaces are the only way to guarantee code renders the same in any environment.
* Put spaces before { in rule declarations.
* Put line breaks between rulesets.
* Place closing braces of declaration blocks on a new line.
* All property declarations should be followed by a semicolon (;).
* Each declaration should appear on its own line.
* In case of a selector with a  single property, the whole block should be written in one line.

## Formatting
* Use hex color codes (e.g. - #000) unless using rgba().
* Use `/* */` for comment blocks since SASS strips out the comments with `//`. If the comments are SASS specific, use `//`.
* Avoid specifying units for zero values, e.g., `margin: 0;` instead of `margin: 0px;`.
* Avoid unnecessary nesting in SASS. Follow the selector guidelines for a better approach.

## Selector conventions
* Class names should preferably be used for selectors.
* Avoid use of IDs as CSS selector as it has a very high specificity and cannot be overridden.
* For things like `header`, `footer` etc, use the HTML5 tags instead of ID.

## Classname conventions
* Classnames should always be lowercase.
* The segments in the classname should be separated by a hyphen (-), don't use camelcase. e.g. (use `chat-item` instead of `chatItem`).
* The classname should be determined by it's role and position in the document. The following approach is preferred - `appname-component-subcomponent`.
* In case of modifiers, no prefix is needed, e.g. `.settings-label.current`, `.room-item.unread`.