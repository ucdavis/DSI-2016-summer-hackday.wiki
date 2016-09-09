# Background of project 

Everyone has some useful functions lying around.  Let's put them into a package with good documentation!

Examples of miscellaneous useful functions

    `# A function combining length() and unique() to save you typing time:

    lun <- function(x) {  
    length(unique(x)
    }
    x <- c(1:10)
    lun(x)
     [1] 10`

    `# A function to convert dimensions in pixels to mm:

    tomm <- function(width, height, dpi = 300) {
    widthout = (width * 25.4) / dpi
    heightout = (height * 25.4) / dpi
    return(c(widthout, heightout))
    }

    tomm(width = 1300, height = 3000)
     [1] 110.0667 254.0000`



## Resources:
### Functional Programming in R
* [Advanced R](http://adv-r.had.co.nz/Functional-programming.html) Hadley Wickham's Functional Programming chapter from his Advanced R book.
* Hilary Parker's post on [writing an R package from scratch](https://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/)

## Help needed: 
* Organization to make this package actually cohesive and not just a total mishmash.  Ideas: naming schemes for related functions, etc.
