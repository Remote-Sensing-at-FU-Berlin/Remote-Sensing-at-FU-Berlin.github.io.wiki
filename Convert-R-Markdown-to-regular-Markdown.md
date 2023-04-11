This website uses regular Markdown. If you are using R Markdown use this terminal commands in RStudio to export it to regular Markdown.

>**Important Note:** If images and plots are attached to the R Markdown, these need to be added also to the website to display correctly. Follow this [tutorial](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/7.-Upload-a-image).

# Preperation
Set your working directory to the parent directory of your .Rmd file.

```r
setwd("path/to/your_file/")
```

Ensure the R Markdown package is installed.

```r
install.packages("rmarkdown")
```

Load the rmarkdown package into your R session.

```r
library(rmarkdown)
```

# Export

Run the following command to convert your R Markdown file to a regular Markdown file:

```r
render("input.Rmd", output_format = "md_document", output_file = "output.md")
```

> Replace with your file names.

# Verify the conversion

Open the folder where you saved the converted Markdown file. Open the .md file with a text editor or a Markdown editor to verify that the conversion was successful.

# Upload

For uploading your file follow this [tutorial](https://github.com/Remote-Sensing-at-FU-Berlin/Remote-Sensing-at-FU-Berlin.github.io/wiki/6.-Upload-a-document).

