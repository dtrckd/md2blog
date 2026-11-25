SRC := $(wildcard *.md)
HTML := $(SRC:.md=.html)

all: $(HTML)


# --html: slides use raw HTML for diagrams
%.html: %.md node_modules
	marp --html $< -o $@

clean:
	rm -f $(HTML)

.PHONY: all clean
