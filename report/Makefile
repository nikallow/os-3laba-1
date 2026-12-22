LATEX ?= pdflatex
FLAGS = -interaction=nonstopmode -halt-on-error -file-line-error
SOURCES = report.tex preamble.tex titlepage.tex $(wildcard inc/*.txt)

report.pdf: $(SOURCES)
	$(LATEX) $(FLAGS) report.tex
	$(LATEX) $(FLAGS) report.tex

clean:
	rm -f report.aux report.log report.out report.fls report.fdb_latexmk

.PHONY: clean
