Markdown is a concise, readable text markup language which can also be used to write research papers. The most powerful Markdown application is Pandoc, a document processor that defines some Markdown extensions for citations, metadata etc. This Markdown dialect with some conventions could be used to generate HTML as expected by dokieli.

## Motivation

* Markdown is less fragile than HTML
* Additional input formats (e.g. Word to Markdown to HTML)
* Possibly normalize documents

## Status

*See a first implementation draft with a real-world article at https://github.com/jakobib/hypertext2019/blob/master/template.html*

## Sketch of a workflos

Create a HTML5 template:

    pandoc -D html5 > template.html
    ...hack,hack,hack...

Create a Markdown file and bibliography file:

    pandoc -t markdown this-paper-is-a-demo.html > paper.md
    ...hack,hack,hack...

Produce HTML:

    pandoc --template=template.html --bibliography=bibliography.bib \
           -o paper.html paper.md

Possibly create filters and apply them during transformation:

    pandoc --template=template.html --bibliography=bibliography.bib \
           --filter=filter-script \
           -o paper.html paper.md

Repeat until template and Markdown file reproduce `this-paper-is-a-demo.html`.

## See also

* http://scholarlymarkdown.com/

