# Protege OWL Editor Plugin

## What Is It?

The HGDB Protege Plugin integrates HyperGraphDB backed storage for OWL 2.0 ontologies with the popular Protege OWL editor (http://protege.stanford.edu/). The core features supported are:

  1. Automatic ontology persistence in HyperGraphDB back-end. Import/Export from/to standard OWL textual formats. All modifications in the editor are automatically persisted in a transactional way.
  1. Versioning of ontologies at the axiom level - every axiom change is recorded and tracked and can be inspected and reverted. That is, version management support full history, commits, rollbacks, reverts etc. One can just version the ontology locally without ever pushing to a remote repo, just like with a any other <a href="https://en.wikipedia.org/wiki/Distributed_version_control" target="_blank">DVCS</a>.
  1. Collaboration features also cover standard DVCS functionality: parallel branches, pushing and pulling to/from remote repositories in a peer to peer fashion. Because the implementation is based on the HyperGraphDB P2P framework, direct exchanges are possible between any two machines connected via the XMPP protocol. 
  1. A few extra improvements to Protege itself that help dealing with large-scale ontologies such as search box for long lists of individuals or properties in some dialog boxes.

## Installation and Compatibility

Protege itself is build on <a href="http://www.osgi.org" target="_blank">OSGI</a> and the plugin comes in the form of several bundles that you install simply by copying over in your Protege home installation directory. The latest release with download instruction is available at:

https://github.com/hypergraphdb/protegeowl/releases


## How to Use the Plugin

If you have any questions, please do not hesitate to seek help on the [HyperGraphDB Google Group](https://groups.google.com/forum/?hl=en#!forum/hypergraphdb)

