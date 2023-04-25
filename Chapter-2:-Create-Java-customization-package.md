Chapter 2: Create Java customization package

Once you installed a nuxeo server and played with it a little bit, you should be noticing that it looks like a plain vanilla installation and lack colors and graphics required to distinguish it from other nuxeo applications.

In this chapter we would create a custom customization artifact. Nuxeo does not really require you use Java. You might end up using only XML extensions, static web resources and javascript but structure of customization package is aligned with java dev tools. 

## Tools needed

* [NodeJS](https://nodejs.org/en) 14-16 installed locally.

* [Nuxeo JavaScript CLI](https://doc.nuxeo.com/nxdoc/nuxeo-cli/) - this tool helps to perform nuxeo server management and it also let you bootstrap a custom java package

* [Intellij Community Edition](https://www.jetbrains.com/idea/download/#section=mac) or if you have a license use ultimate edition. You can use VIM or VS Code if you are more inclined to use these tools. Just be prepared to edit a lot of files.

## Project bootstrap

