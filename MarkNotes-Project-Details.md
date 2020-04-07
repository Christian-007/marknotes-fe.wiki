Hi, this is the wiki of MarkNotes app. It will contain any useful information regarding the development of this app!

# Description
The goal of this app is to create a note app that lets users to use a markdown format (basically a markdown note app). This front end repository will serve as the main User Interface of the note app, which will consume the Backend from another repo (which will be created in the near future).

# Core Technology
The core of this app is the markdown parser which will hugely help me to convert any of markdown formats into the readable article format. As a result, finding a markdown parser 3rd party package and learning how it works will surely help fasten this project. As of now, the markdown parser that will be chosen is called markdown-it (https://github.com/markdown-it/markdown-it). The reason is because it has the syntax highlighting feature which will help beautify the snippet codes.

## Markdown-it
- Syntax Highlighting
- It turns out we can style the converted markdown with CSS (the generated markdown has a `<pre>` tag wrapped).