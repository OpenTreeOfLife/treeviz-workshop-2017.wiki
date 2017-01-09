## What

A meeting of phylogenetic biologists and software developers, to present, discuss, and implement ideas about interoperability across tree viewers, and a phylogenetic visualization grammar.

## Why

Producing visualizations of phylogenetic trees and associated annotations, decorations, etc. is currently done using idiosyncratic methods that include dedicated GUI applications (e.g. FigTree, Mesquite), scriptable tools based on R and Python (e.g. ggtree, ETE2, Ivy), and an expanding set of browser-based services (Evolview, itol, Open Tree Illustrator).

For the most part, these various tools are unable to communicate with one another -- for example, you can't save a chronogram showing BEAST node-age error bars from FigTree, and open it in another tool to add additional decorations, like boxes, bars, or labels highlighting particular clades of interest.

Also, the final rendered image, while informative visually, is stripped of the data upon which it is based. For example, there is currently no way of saving a tree figure that preserves the information that the numbers above the branches are bootstrap values.

### Expected outcomes

(I'm just spitballing here. Edit or remove at will. --RAV)

- A simple vocabulary of tree viz terms that can be embedded in tree data and visualized by tree viewers. This vocabulary
includes an explanation of what each term means, a description of how it should be visualized, any prior art (e.g. whether and how this term occurs in PhyloXML, FigTree, NHX, etc.). Examples: `bootstrap`, `posterior`, `duplication`, `speciation`,
`extinction`, and maybe also: `image`, `color`, `weight`, `font` (family? face? style? weight?), etc. This vocabulary can potentially be used on the semantic web (i.e. it has a namespace) but also in flat text file formats that allow key/value annotations to be embedded.
- A library of visual examples of the terms of the vocabulary. These would be publication-quality, vector images produced by a compliant viewer (i.e. not faked using Illustrator).
- A library of example data files that demonstrate how the terms of the vocabulary can be embedded in different data formats, possibly with the aid of additional files (e.g. stylesheets).
- One or more reference implementations, i.e. updated code bases of popular tree viewers that can consume the example data files and display them.
- A small manuscript-in-prep that discusses our work and that includes a call to action for tree viz developers to accommodate these terms and promote tree viz interoperability.

## Who

* Richard Ree (organizer)
* Jim Allman
* Arlin Stoltzfus
* Daisie Huang
* Mike Alfaro
* Jaime Huertas
* Rutger Vos
* Nico Franz
* Scott Chamberlain
* Dail Laughinghouse?
* Luke Harmon (Arbor)?
* Curt Lisle?
* Karen Cranston (Open Tree)?
* Brian O'Meara (Phylotastic)?
* Evolview?
* David and/or Wayne Maddison?
* Alexis Stamatakis?
* RevBayes -- Sebastian Hohna?
* Jeet Sukumaran?
* Liam Revell?
* Dan Rabosky?
* Ben Stover (TreeGraph2)?
* James Rosindell?
* Mark Westneat (Futurephy)?
* Damien M. de Vienne (Lifemap)?

## When

Date TBD, targeting 3 days in late April 2017

## Where

The Field Museum, Chicago, IL