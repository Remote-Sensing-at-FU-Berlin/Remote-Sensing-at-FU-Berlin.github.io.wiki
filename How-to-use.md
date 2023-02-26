# Updating a document
1. **Go to the [page](https://remote-sensing-at-fu-berlin.github.io) you want to edit**
2. **Click on the `pencil icon` on the upper right corner to go to the github page** 

_You need to be logged into github to proceed here._

3. **Click again on the `pencil icon`**
4. **Make your changes, more information on the syntax [here](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown-Introduction)**
5. **When you're happy with your changes, save by clicking `Commit changes`** 

_Committing directly to the main branch will make your changes visible after few minutes. If you want to save your work but aren't ready to make it visible, you can select Create a new branch for this commit and start a pull request._

_More on that [here](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)_

# Creating a new document or project
1. **Go to [/docs](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/tree/main/docs)**
2. **To create a new project document, go into the project and `Add file > Create new file` or `Add file > Upload files` with the name `your_file.md`**

_To create a new project directory, name your file_ **`your_project/your_file.md`**.

4. **Go to [mkdocs.yml](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-SensingÜ-at-FU-Berlin.github.io/blob/main/mkdocs.yml) and add your document with this syntax** 

_usually, you just need to add the last line to the existing document tree._

```yml
nav:
    
    - Your project:
            - Your document: ./your_project/your_file.md
```
5. **Commit your changes**

_More on that [here](https://www.mkdocs.org/user-guide/writing-your-docs/#configure-pages-and-navigation)_

# References

- [Mkdocs](https://www.mkdocs.org/user-guide/)
- [Theme (Material for Mkdocs)](https://squidfunk.github.io/mkdocs-material/setup/changing-the-colors/)
- [Github Pages](https://docs.github.com/en/pages)