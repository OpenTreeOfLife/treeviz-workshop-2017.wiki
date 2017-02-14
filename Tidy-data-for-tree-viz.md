## Principles as applied to visualizing data/annotations on phylogenies

(Rick's thoughts)

"Figure" = information required to render one or more trees and data associated with the component nodes and internodes.

Information consists of:

* Tree = Newick file
* Data = table associated with a tree (or trees)
* Meta = json file that
    * links data tables to trees
    * for each table, describes how data rows map to tree parts
    * describes style "transforms" that convert data values into visual elements

### Tidy data principles

1. Each variable forms a column

  * essential: column(s) that map rows to tree part (node, internode, segment of internode)
    * e.g. the "ape index", node label, 2 columns of labels that specify their MRCA, ...
    * standards or conventions for specifying this in the meta json file
  * columns for "raw" data keys and values (bootstrap value, taxon name, ...)
  * columns for style info keys and values (font size, color, ...)
    * could be separate from data table?

2. Each observation forms a row

  * observation = granular item having a raw value and visual representation (bootstrap, ancestral state, ...)

3. Each type of observational unit forms a table

  * 

# 

[Tidy data](http://vita.had.co.nz/papers/tidy-data.pdf)