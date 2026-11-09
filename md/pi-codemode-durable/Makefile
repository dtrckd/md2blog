MARP := ./node_modules/.bin/marp
SRC := $(wildcard *.md)
HTML := $(SRC:.md=.html)

all: $(HTML)

node_modules: package.json
	npm install
	touch $@

# --html: slides use raw HTML for diagrams
%.html: %.md node_modules
	$(MARP) --html $< -o $@

clean:
	rm -f $(HTML)

.PHONY: all clean
