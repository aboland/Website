# Personal Website

This is a repo for my personal website.  

I have recently changed the website so that it is built using rmarkdown’s site generator. This has simplifed the structure of the files needed for the site.

Check out the live version [here](http://aboland.ie/).

The checked-in site and standalone presentations use jQuery 3.8.0.
R Markdown supplies the site's jQuery through the installed `jquerylib`
package. After running `rmarkdown::render_site("markdown")`, check the script
references in `public_html/` before publishing. An older `jquerylib` can
restore an older jQuery bundle and references to it.
