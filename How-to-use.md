# Updating a document
1. Go to the [website](https://remote-sensing-at-fu-berlin.github.io) page you want to edit
2. Click to **pencil icon** on the upper right corner to go to the github page (You need to be logged into github to proceed here)
3. Click again on the **pencil icon**
4. Make your changes
5. Follow these [steps](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github#saving-your-work), for commiting your work


# Creating a new document
1. Go to the project repository and create a new document
3. Go to [mkdocs.yml](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/blob/main/mkdocs.yml) and add your document with this syntax (usually, you just need to add the last line)

```yml
nav:
    
    - Project:
        - Subproject:
            - Document name: ./projectrepository/file_name.md
```
3. Commit your changes