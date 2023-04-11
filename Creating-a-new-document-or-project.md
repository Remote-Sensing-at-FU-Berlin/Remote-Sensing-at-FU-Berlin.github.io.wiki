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