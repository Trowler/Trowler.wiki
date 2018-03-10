# Installation
> Make sure you have NodeJS LTS or 9 installed before installing Trowler

Open a terminal, and write:
```
npm i -g trowler
```
You now have Trowler.

> We currently support macOS and Linux, it might work on Windows, but we're not sure.
# Using the CLI
To use the CLI, simply write this:
```
trowler
```
Trowler will ask you 2 questions:
- The name of your project, it will create a folder with this name.
> Make sure that your project name doesn't have any space and that there are no existing folders with the same name.
- The repo that we'll use as the template. You can give the repo either by copy-pasting the GitHub URL, or by giving the author/repo, like: `CrypTools/template` for example.

Once Trowler will have this data, it will clone the repo, execute the `testCommand` (the command used to initiate your new project or execute some tests).

# NodeJS API
Trowler can be required as any NPM modules. Here are the functions provided:

`.name`: Your new project name.  
Ex: `trowler.name = "website"`

`.url`: The template URL.  
Ex: `trowler.url = "https://gtihub.com/CrypTools/template"`

`.generate()`: Will generate your project using the information given.  
Ex:
```
trowler.generate().then(() => {
    console.log("Project generated")
})