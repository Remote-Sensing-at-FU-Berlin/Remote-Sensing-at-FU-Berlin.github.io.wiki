>**Important Note:** [Edit](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown/_edit) this Wiki page to see the syntax.

# Headings
The number of hashtags before the headings indicate the level. For example, [Headings](#headings) is a level 1 heading, [Unordered list](#unordered-list) is a level 2 heading.

# Formatting

*Cursive*

**Bold**

_Underscore_ (only on website)

__Double Underscore__ (only on website)

> This is a quote

# List

## Unordered list

- Object 1
- Object 2

## Ordered list

1. object 1
2. object 2

# Tasks

- [x] Lorem ipsum dolor sit amet, consectetur adipiscing elit
- [ ] Vestibulum convallis sit amet nisi a tincidunt
    * [x] In hac habitasse platea dictumst
    * [x] In scelerisque nibh non dolor mollis congue sed et metus
    * [ ] Praesent sed risus massa
- [ ] Aenean pretium efficitur erat, donec pharetra, ligula non scelerisque

# Horizontal rules

---

# Code

## Inline code

This is a inline `code`

## General code block

```
file.md
```

## R code block

```r
install.packages ("terra")
library (terra)
plot(NDVI)
```

## Python code block

```py
print("Hello, world!")
```

## JavaScript code block

```js
var image = ee.Image('LANDSAT/LC08/C01/T1_TOA/LC08_044034_20140318');
```

## Diagramm code block

``` mermaid
graph LR
  A[Start] --> B{Error?};
  B -->|Yes| C[Hmm...];
  C --> D[Debug];
  D --> B;
  B ---->|No| E[Yay!];
```


# Tables

## Left alignment
| Method    | Description     |
|:----------|:----------------|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |

## Right alignment
| Method    | Description     |
|----------:|----------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |

## Center alignment
| Method    | Description     |
|:---------:|:---------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |

# Links

This is a [link](https://remote-sensing-at-fu-berlin.github.io)

The part in the square brackets is the display name and the part in the round brackets is the https link.

You can also link to different files. For this you need to link to the relative path. If the file is in the same project the name of the file is enough.

It would look like this: [Look here](docs/another_project/your_file.md)

# Images

## Image links

You can link to a image from the internet like this:

![](https://www.fu-berlin.de/en/sites/fubest/_inhaltselemente_rd/slideshow/_bilder/FU-Berlin.jpg?width=1000)

## Image files

For displaying image files you need to add them in the "assets" folder of your project. For this follow this [tutorial](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Upload-a-image).

To link to the image you need to specify the relativ path like this:

> Make sure your images are named uniquely so you dont overwrite existing files.

```
![](docs/gis/assets/image.png)
```

# Formulas
Formulas can either be inserted as images or you can use the latex syntax:

Equation in a line with one $ sign: $A = \pi*r^{2}$  

Equation in a separate line with two $$ signs: 

$$E = mc^{2}$$ 

# Footnotes

## In the text

Lorem ipsum[^1] dolor sit amet, consectetur adipiscing elit.[^2]

## In the footer

[^1]: Lorem ipsum dolor sit amet, consectetur adipiscing elit.

# Other
- [Tooltips](https://squidfunk.github.io/mkdocs-material/reference/tooltips/#usage)
- [Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/#usage)
- [Text Hightlighting](https://squidfunk.github.io/mkdocs-material/reference/formatting/#highlighting-text)
- [Image Alignment](https://squidfunk.github.io/mkdocs-material/reference/images/#usage)
- [Code block Languages](https://pygments.org/docs/lexers/#lexers-for-the-r-s-languages)
- [Code block Diagramms](https://squidfunk.github.io/mkdocs-material/reference/diagrams/#usage).
- [Code block Annotations](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-a-title)
- [Code block Titles](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-annotations) 
- [Code block Line numbers](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-line-numbers)
- [Code block Line hightlighting](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#highlighting-specific-lines)
- [Code block Grouping](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/#grouping-code-blocks)

# References
- [Simple Markdown](https://www.markdownguide.org/cheat-sheet/)
- [Extended Markdown](https://squidfunk.github.io/mkdocs-material/reference/)
- [Latex Cheatsheet](https://tilburgsciencehub.com/building-blocks/collaborate-and-share-your-work/write-your-paper/amsmath-latex-cheatsheet/)
- [Official documentation](https://www.latex-project.org/help/documentation/usrguide.pdf)