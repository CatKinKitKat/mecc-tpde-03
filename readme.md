pandoc ~/IPBeja/TPDE/03/ficha.md --from=markdown --to=latex --standalone --template=./pandoc-template.tex --top-level-division=chapter --syntax-highlighting=none --biblatex -M lof=false -M lot=false --output=$HOME/IPBeja/TPDE/03/ficha.tex && latexmk -xelatex -output-directory=$HOME/IPBeja/TPDE/03 $HOME/IPBeja/TPDE/03/ficha.tex

Usei AI para corrigir o markdown para funcionar no template LaTeX do Pandoc.

https://github.com/CatKinKitKat/mecc-beamer-template

## Build

```sh
pandoc ficha.md -o ficha.tex --standalone --template=pandoc-template.tex
xelatex ficha.tex
xelatex ficha.tex
```

The template uses the same article style as the IICC activities: 11pt A4, 2.5cm margins, Portuguese babel.
