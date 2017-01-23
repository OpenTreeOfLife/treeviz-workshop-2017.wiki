# Visualizing trees and their annotations: making it easier to share, re-use, and automate workflows

## What

A catalysis meeting of phylogenetic biologists and software developers, to present, discuss, and begin to implement ideas on this topic

## Why

### Summary

Tools for visualizing trees are proliferating, but the dominant paradigm remains the production of a visualization graphic, not a serialized data object that preserves the tree, annotation data, and styling/formatting directives. We are planning a catalysis meeting of developers and users to brainstorm ways to achieve greater portability and transparency in this process.

### Background

Creating tree figures annotated with information (from taxonomy, comparative analyses, etc.) is a routine practice, but existing workflows are suboptimal from the standpoint of sharing and reuse. For example, producing a publication-ready figure typically involves a series of steps and software tools that yields a static image, but does not preserve the choices made in selecting the annotation data (e.g., clade support values) and rendering it on the tree (e.g., as text labels or branch width). In other words, the process is one-way, and a dead end; a human can view the figure, but cannot easily modify, augment, or reuse the underlying information in other contexts (e.g., add an ancestral state reconstruction on the same tree).

At the same time, tools for visualizing trees and their annotations are proliferating, especially browser-based ones (e.g., [phylogeny.io](http://phylogeny.io/), [treegraph2[(http://treegraph.bioinfweb.info/), [iTOL](http://itol.embl.de/), [Lifemap](http://lifemap.univ-lyon1.fr/), [Tree Illustrator](https://github.com/OpenTreeOfLife/tree-illustrator)) that offer great potential for integration with web services and remote collaboration. These tools present a diversity of capabilities and interfaces by which users can compose a tree visualization. However, conspicuously lacking in this growing ecosystem are ways to save or serialize compositions in a portable format that preserves the selection and rendering of annotation data (in addition to the tree itself).

At the catalysis workshop, developers and users of tree viz tools will focus on brainstorming about ways to make the process of composing and sharing figures more portable and transparent. Primary activities will be discussions, lightning talks/demos, and breakouts, e.g. for hacking.

Motivation for the meeting arose out of the general goals of the Open Tree and Phylotastic projects, and a series of informal hangouts over the latter half of 2016 by several folks involved in those projects and others, coordinated by Arlin Stoltzfus. The meeting is organized by Rick Ree and funded through the Open Tree NSF grant.

### Expected outcomes

An evolving list based on ongoing discussions.

- A simple vocabulary of tree viz terms that can be embedded in tree data and visualized by tree viewers. This vocabulary
includes an explanation of what each term means, a description of how it should be visualized, any prior art (e.g. whether and how this term occurs in PhyloXML, FigTree, NHX, etc.). Examples: `bootstrap`, `posterior`, `duplication`, `speciation`,
`extinction`, and maybe also: `image`, `color`, `weight`, `font` (family? face? style? weight?), etc. This vocabulary can potentially be used on the semantic web (i.e. it has a namespace) but also in flat text file formats that allow key/value annotations to be embedded.
- A library of visual examples of the terms of the vocabulary. These would be publication-quality, vector images produced by a compliant viewer (i.e. not faked using Illustrator).
- A library of example data files that demonstrate how the terms of the vocabulary can be embedded in different data formats, possibly with the aid of additional files (e.g. stylesheets).
- One or more reference implementations, i.e. updated code bases of popular tree viewers that can consume the example data files and display them.
- A small manuscript-in-prep that discusses our work and that includes a call to action for tree viz developers to accommodate these terms and promote tree viz interoperability.

## Who

Names in the form of a question have not yet been confirmed. If you are reading this and would like an invitation, please contact [Richard Ree](mailto:rree@fieldmuseum.org).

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

May 4-5 (Thursday and Friday)

## Where

The Field Museum, Chicago, IL