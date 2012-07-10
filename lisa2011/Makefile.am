MOSTLYCLEANFILES = *.aux *.log *.dvi *.pdf *~

LATEX_FILES := $(wildcard *.tex)
EXTRA_DIST = $(LATEX_FILES) master.pdf local.bib master.bbl

all-am: master.pdf

master.pdf: $(LATEX_FILES)
	pdflatex master.tex

master.dvi: $(LATEX_FILES)
	latex master.tex
