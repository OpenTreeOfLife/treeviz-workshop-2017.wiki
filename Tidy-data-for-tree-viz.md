## Principles as applied to visualizing data/annotations on phylogenies

(Rick's thoughts)

"Figure" = rendering of one or more trees and data associated with the component nodes and internodes.

Tree = Newick file
Data = table that is a associated with a tree
Meta = json file that links data tables to trees and describes how data rows map to tree parts

1. Each variable forms a column

  * essential: column(s) that map rows to tree part (node, internode, segment of internode)
  * columns for "raw" data keys and values (bootstrap value, taxon name, ...)
  * columns for style info keys and values (font size, color, ...)

2. Each observation forms a row

  * observation = granular item having a raw value and visual representation

3. Each type of observational unit forms a table

  * 

# 

[Tidy data](http://vita.had.co.nz/papers/tidy-data.pdf)