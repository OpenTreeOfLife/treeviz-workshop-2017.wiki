# Visualizing trees and their annotations: making it easier to share, re-use, and automate workflows

## What

A catalysis meeting of phylogenetic biologists and software developers, to present, discuss, and begin to implement ideas on this topic

## Why

### Summary

Tools for visualizing trees are proliferating, but the dominant paradigm remains the production of a visualization graphic, not a serialized data object that preserves the tree, annotation data, and styling/formatting directives. We propose a catalysis meeting of developers and users to brainstorm ways to achieve greater portability and transparency in this process.

### Background

Creating tree figures annotated with information (from taxonomy, comparative analyses, etc.) is a routine practice, but existing workflows are suboptimal from the standpoint of sharing and reuse. For example, producing a publication-ready figure typically involves a series of steps and software tools that yields a static image, but does not preserve the choices made in selecting the annotation data (e.g., clade support values) and rendering it on the tree (e.g., as text labels or branch width). In other words, the process is one-way, and a dead end; a human can view the figure, but cannot easily modify, augment, or reuse the underlying information in other contexts (e.g., add an ancestral state reconstruction on the same tree).

At the same time, tools for visualizing trees and their annotations are proliferating, especially browser-based ones (e.g., [phylogeny.io](, treegraph2, iTOL, Lifemap, Tree Illustrator) that offer great potential for integration with web services and remote collaboration. These tools present a diversity of capabilities and interfaces by which users can compose a tree visualization. However, conspicuously lacking in this growing ecosystem are ways to save or serialize compositions in a portable format that preserves the selection and/or rendering of annotation data (in addition to the tree itself).

We envision a catalysis workshop where developers and users of tree viz tools can focus on brainstorming about ways to make the process of composing and sharing figures more portable and transparent. Primary activities will be discussions, lightning talks/demos, and breakouts, e.g. for hacking.

Motivation for the meeting arose out of the general goals of the Open Tree and Phylotastic projects, and a series of informal hangouts over the latter half of 2016 by several folks involved in those projects and others, coordinated by Arlin Stoltzfus. The meeting is organized by Rick Ree and funded through the Open Tree NSF grant.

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