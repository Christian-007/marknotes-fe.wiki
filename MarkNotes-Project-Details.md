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

# Design Patterns Used
I will try to implement some design patterns if there's any suitable use case upon building this project. As such, the implemented design patterns will be documented as follows.

## Ngrx Pattern
The core of Marknotes _State Management _ pattern. This significantly improves the code and maintainability, but comes with trade-offs that make the overall codebase more complicated than ever(just like any design patterns). On top of that, it has a really steep learning curve; it took me quite a while to understand the basics as it requires not only an understanding of `Redux` principle, but also `RxJs` (specifically `map` operators). In Marknotes, some of `ngrx` features are used:
- `@ngrx/store`
- `@ngrx/effects`
- `@ngrx/selectors`
- `@ngrx/entity` --> for reducing boilerplate when dealing with `entity` type of data by providing built-in _CRUD_ operations (`addOne()`, `addMany()`, `updateOne()`, etc.)

## Strategy Pattern
This is currently used for handling the way _User_ data to be saved into the storage. The flow looks something like the following:
- User (not logged in) --> use `LocalStorageStrategy` (all data will be saved on Local Storage).
- User (logged in) --> use `BackendStrategy` (data will be saved into the Backend server DB).

# Wild Ideas
- Design System: think about the UI component existed so far, they can be put into a really simple Design System (like Note List on the Sidebar, it has an empty and non-empty state).

# References
- Store Pattern -> https://gebyte.com/state-management-in-angular-with-observable-store-services/