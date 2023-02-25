# Headings
The number of hashtags before the headings indicate the level. For example, [Headings](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown-Introduction/_edit#headings) is a level 1 heading, [Unordered list](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown-Introduction/_edit#unordered-list) is a level 2 heading.

```
# Heading 1
## Heading 2
```

# Formatting

*Cursive*

**Bold**

```
*Cursive*

**Bold**
```

# List

## Unordered list

- Object 1
- Object 2

```
- Object 1
- Object 2
```

## Ordered list

1. object 1
2. object 2

```
1. object 1
2. object 2
```

# Code

This is inline `code`

This is a general code block

```
file.md
```

This is an R code block.

```R
install.packages ("terra")
library (terra)
plot(NDVI)
```

Each code chunk will appear later in the HTML as a separate paragraph.

```r
setwd("C:\\Path\\to\\your\\directory")
```

# Quotes
This is what a quote looks like, the second quote also has the font size set smaller. 

> This is a quote in normal font size. 

# Links

This is a [link](https://remote-sensing-at-fu-berlin.github.io/arcgispro-tutorials/bildinterpretation_mit_google_earth/). The part in the square brackets is the display name and the part in the round brackets is the https link.

# Images
Here I include an image that is in the "assets" folder. If I save the images in another folder, you have to specify the relative path accordingly.

![](docs/assets/logo.png)

# Formulas
Formulas can either be inserted as images or you can use the latex formatting:

Equation in a line $A = \pi*r^{2}$   

Equation in a separate line: 

$$E = mc^{2}$$ 

# Other

When you are satisfied, "commit" your changes. This will be updated automatically on the website. Here are some references.

- [Markdown](https://www.markdownguide.org/cheat-sheet/)
- [Advanced Markdown for the website](https://squidfunk.github.io/mkdocs-material/reference/)

- [Latex Cheatsheet](https://tilburgsciencehub.com/building-blocks/collaborate-and-share-your-work/write-your-paper/amsmath-latex-cheatsheet/)
- [Official documentation](https://www.latex-project.org/help/documentation/usrguide.pdf)

Have fun!