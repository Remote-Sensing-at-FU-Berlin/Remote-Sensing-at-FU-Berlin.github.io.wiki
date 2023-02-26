# Headings
The number of hashtags before the headings indicate the level. For example, [Headings](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown-Introduction/_edit#headings) is a level 1 heading, [Unordered list](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/Markdown-Introduction/_edit#unordered-list) is a level 2 heading.

```
# Heading 1
## Heading 2
```

# Formatting

*Cursive*

**Bold**

_Underscore_ (only on website)

__Double Underscore__ (only on website)

> This is a quote

```
*Cursive*

**Bold**

_Underscore_

__Double Underscore__

> This is a quote 
```

## More on formating

- [Hightlighting](https://squidfunk.github.io/mkdocs-material/reference/formatting/#highlighting-text)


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

# Tasks

- [x] Lorem ipsum dolor sit amet, consectetur adipiscing elit
- [ ] Vestibulum convallis sit amet nisi a tincidunt
    * [x] In hac habitasse platea dictumst
    * [x] In scelerisque nibh non dolor mollis congue sed et metus
    * [ ] Praesent sed risus massa
- [ ] Aenean pretium efficitur erat, donec pharetra, ligula non scelerisque

```
- [x] Lorem ipsum dolor sit amet, consectetur adipiscing elit
- [ ] Vestibulum convallis sit amet nisi a tincidunt
    * [x] In hac habitasse platea dictumst
    * [x] In scelerisque nibh non dolor mollis congue sed et metus
    * [ ] Praesent sed risus massa
- [ ] Aenean pretium efficitur erat, donec pharetra, ligula non scelerisque
```


# Horizontal rules

---

```
---
```

# Code

## Inline code

This is a inline `code`

## General code block

This is a general code block, which will not highlight the language specific syntax. Each code chunk will appear as a separate paragraph.

```
file.md
```

## R code block

_Note that the following code block is only supported on the website, so github does not display it correctly_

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

## More on formatting code blocks

- [Languages](https://pygments.org/docs/lexers/#lexers-for-the-r-s-languages)
- [Diagramms](https://squidfunk.github.io/mkdocs-material/reference/diagrams/#usage).
- [Annotations](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-a-title)
- [Titles](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-annotations) 
- [Line numbers](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-line-numbers)
- [Line hightlighting](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#highlighting-specific-lines)
- [Grouping](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/#grouping-code-blocks)

# Tables

## Left alignment
| Method    | Description     |
|:----------|:----------------|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |


```
| Method    | Description     |
|:----------|:----------------|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |
```

## Right alignment
| Method    | Description     |
|----------:|----------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |


```
| Method    | Description     |
|----------:|----------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |
```

## Center alignment
| Method    | Description     |
|:---------:|:---------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |


```
| Method    | Description     |
|:---------:|:---------------:|
| GET       | Fetch resource  |
| PUT       | Update resource |
| DELETE    | Delete resource |
```

# Links

This is a [link](https://remote-sensing-at-fu-berlin.github.io). The part in the square brackets is the display name and the part in the round brackets is the https link.

```
[link](https://remote-sensing-at-fu-berlin.github.io)
```

You can also link to different files. For this you need to link to the relative path. If the file is in the same project the name of the file is enough.

```
[Look here](your_file.md)
```

In a different project it would look like this:

```
[Look here](docs/another_project/your_file.md)
```

# Images
Here I include an image that is in the "assets" folder. If I save the images in another folder, you have to specify the relative path accordingly. Note the exlamation mark

![](docs/assets/logo.png)

```
![](docs/assets/logo.png)
```

## More on images

- [Alignment](https://squidfunk.github.io/mkdocs-material/reference/images/#usage)

# Formulas
Formulas can either be inserted as images or you can use the latex syntax:

Equation in a line with one $ sign: $A = \pi*r^{2}$  

```
$A = \pi*r^{2}$  
``` 

Equation in a separate line with two $$ signs: 

$$E = mc^{2}$$ 

```
$$E = mc^{2}$$ 
```

# Footnotes

## In the text

```
Lorem ipsum[^1] dolor sit amet, consectetur adipiscing elit.[^2]
```
## In the footer

```
[^1]: Lorem ipsum dolor sit amet, consectetur adipiscing elit.
```

# Other

- [Tooltips](https://squidfunk.github.io/mkdocs-material/reference/tooltips/#usage)
- [Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/#usage)

# References

## Markdown
- [Simple Markdown](https://www.markdownguide.org/cheat-sheet/)
- [Extended Markdown](https://squidfunk.github.io/mkdocs-material/reference/)
- [Latex Cheatsheet](https://tilburgsciencehub.com/building-blocks/collaborate-and-share-your-work/write-your-paper/amsmath-latex-cheatsheet/)
- [Official documentation](https://www.latex-project.org/help/documentation/usrguide.pdf)

## Mkdocs (Website tool)
- [Mkdocs](https://www.mkdocs.org/user-guide/)
- [Theme (Material for Mkdocs)](https://squidfunk.github.io/mkdocs-material/setup/changing-the-colors/)

Have fun!