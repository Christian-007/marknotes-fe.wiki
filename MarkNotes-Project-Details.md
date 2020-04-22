Hi, this is the wiki of MarkNotes app. It will contain any useful information regarding the development of this app!

# Description
The goal of this app is to create a note app that lets users to use a markdown format (basically a markdown note app). This front end repository will serve as the main User Interface of the note app, which will consume the Backend from another repo (which will be created in the near future).

# Core Technology
The core of this app is the markdown parser which will hugely help me to convert any of markdown formats into the readable article format. As a result, finding a markdown parser 3rd party package and learning how it works will surely help fasten this project. 
As of now, the markdown parser that will be chosen is called `marked` (https://github.com/markedjs/marked). The reason is quite obvious, because it is popular (many stars), fast, and compatible with `highlight.js` (https://highlightjs.org/) the syntax highlighting feature which will help beautify the snippet codes. On top of that, we need to make sure the inputted markdown is safe to be rendered onto HTML. To do that, we would need to sanitize the input, which we can do with the help of `DOMPurify` (https://github.com/cure53/DOMPurify). With all of these, we should have a very good Markdown Editor!
- `marked` --> the markdown parser.
- `highlight.js` --> syntax highlighting add-ons that is configured onto `marked`.
- `DOMPurify` --> DOM Sanitizer to make sure the inputted markdown is safe for HTML.

## Marked
- Syntax Highlighting
- It turns out we can style the converted markdown with CSS (the generated markdown has a `<pre>` tag wrapped).

# Wild Ideas
- Design System: think about the UI component existed so far, they can be put into a really simple Design System (like Note List on the Sidebar, it has an empty and non-empty state).

# References
- Store Pattern -> https://gebyte.com/state-management-in-angular-with-observable-store-services/