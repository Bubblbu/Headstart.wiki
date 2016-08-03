This page provides a very short introduction to SASS (mainly useful links) and the new stylesheet structure in Headstart.

## What is SASS?

SASS is a CSS extension that basically makes writing and organizing CSS a lot easier. Only .scss files are written manually and SASS converts the authored `.scss` files to a single `.css` file.

## Installing SASS

Very straighforward:

[http://sass-lang.com/install](http://sass-lang.com/install) covers all Windows, Max & Linux.

## How to SASS

Syntax: [http://sass-lang.com/guide](http://sass-lang.com/guide)

Once installed run

    sass --watch path/to/headstart/vis/stylesheets/

and SASS will continue to watch all the files in the folder and recreate `main.css` as soon changes are detected.

# Headstart Stylesheet Architecture

The current architecture was inspired by a few proposed project structures ([Source 1](https://www.sitepoint.com/architecture-sass-project/), [Source 2](http://thesassway.com/beginner/how-to-structure-a-sass-project)) and adapted to Headstart.

*Nice to know*: If a filename begins with a underscore (e.g. `_colors.scss`) SASS will not convert it to a standalone file. In our case the only file without an underscore is `main.scss`, which means that SASS will only output one file (`main.css`).

This main file imports all other files (e.g. `@import "base/colors";`) and thus creates our main stylesheet.

	|   main.scss                 // Main scss file that imports all other files
	|
	+---base                      // Base files defining colors, reset, typography, etc
	|       _colors.scss
	|       _reset.scss
	|       _typography.scss
	|
	+---components                // Reusable components across
	|       _animations.scss
	|       _buttons.scss
	|       _filters.scss
	|       _input.scss
	|
	+---layout                    // Defines the macro structure of Headstart
	|       _forms.scss
	|       _grid.scss
	|
	+---modules                   // Micro structure of Headstart (Map viz, list explorer, timeline, ...)
	|   |   _list.scss
	|   |   _map.scss
	|   |   _popup.scss
	|   |   _timeline.scss
	|   |
	|   +---list                  // List elements such as the header, the individual list entries
	|   |       _entry.scss
	|   |       _header.scss
	|   |       _list-show-button.scss
	|   |
	|   \---map                   // Bubble style, paper style, map title
	|           _bubbles.scss
	|           _header.scss
	|           _papers.scss
	|
	\---utils                     // Useful mixins and variables for reuse across other stylesheets
	        _mixins.scss
	        _variables.scss