<h1>What Is It?</h1>
	      
<p>
<strong>HyperGraphDB</strong> is a general purpose, open-source data storage mechanism based on a powerful knowledge management formalism known as <em>directed hypergraphs</em>. While a persistent memory model designed mostly for knowledge management, AI and semantic web projects, it can also be used as an embedded object-oriented database for Java projects of all sizes. Or a graph database. Or a (non-SQL) relational database.
</p>
	      
<p>
Read Alex Popescu's <a target="_blank" href="http://nosql.mypopescu.com/post/942594519/what-is-hypergraphdb">
HyperGraphDB interview</a> with Borislav Iordanov for a high-level overview. 
</p>
	      
<p>
Watch Borislav Iordanov's 
<a target="_blank" href="http://www.infoq.com/br/presentations/hypergraphdb-nosql-grafos">
HyperGraphDB Presentation at StrangeLoop 2010</a>. 
</p>
              
<p>
Watch a presentation by Victor Puente (in Portuguese) given at Sao Paulo TDC conference:
<a target="_blank"   
    href="http://www.infoq.com/presentations/HyperGraphDB">http://www.infoq.com/presentations/HyperGraphDB</a>
</p>
	      
<h3>Feature Summary</h3>
<ul>
    <li>Powerful data modeling and knowledge representation.</li> 
    <li>Graph-oriented storage.</li>
    <li>N-ary, higher order relationships (edges) between graph nodes.</li>
    <li>Graph traversals and relational-style queries.</li>
    <li>Customizable indexing.</li>
    <li>Customizable storage management.</li>
    <li>Extensible, dynamic DB schema through custom typing.</li>
    <li>Out of the box Java OO database.</li>
    <li>Fully transactional and multi-threaded, MVCC/STM. Non-blocking concurrent writes and reads!</li>
    <li>P2P framework for data distribution.</li>
</ul>
	    
<h1>Application Components</h1>

<p>
  Besides covering persistence of Java objects, the core database engine targets exclusively the implementation of generalized, typed, directed hypergraphs. As a meta-model those are pretty powerful and subsume most data models. But practical applications are built within a specific domain and sometimes follow an existing industry standard.
</p>

<p>
  HyperGraphDB application components implement various domain models, standards, algorithms and domain-specific tools, taking advantage of its generality. Every entity in those components is ultimately a HyperGraphDB atom, which makes it possible to integrate and compose them naturally. 
</p>

<table>
  <thead><tr><th>Component</th><th>Description</th></tr></thead>
  <tbody valign="top">
    <tr><td><a href="learn?page=Json&project=hypergraphdb">JSON</a></td><td>Implementation of <a target="_blank" href="http://json.org">JSON</a> storage as a hypergraph - JSON structures as graphs rather 
    than blobs as commonly implemented in so called "document-oriented" database.</td></tr>
    <tr><td><a href="learn?page=WordNet&project=hypergraphdb">WordNet</a></td><td>Representation of the lexical WordNet database from Princeton.</td></tr>
    <tr><td><a href="learn?page=TopicMaps&project=hypergraphdb">TopicMaps</a></td><td>Implementation of the Topic Maps 1.0 standard.</td></tr>
    <tr><td><a href="learn?page=SesameSail&project=hypergraphdb">RDF via Sail</a></td><td>Implementation of the RDF standard using the <a target="_blank" href="http://www.openrdf.org">openRDF.org</a> Sesame framework.</td></tr>
    <tr><td><a href="learn?page=OwlTwoPointZero&project=hypergraphdb">OWL 2.0</a></td><td>Full implementation of the OWL 2.0 standard with distributed versioning and a 
    <a target="_blank" href="http://protege.stanford.edu">Protege</a> plugin.</td></tr>
    <tr><td><a href="learn?page=ProtegePlugin&project=hypergraphdb">Protege Plugin</a></td><td>Integration of HyperGraphDB backed ontology storage into the popular <a target="_blank" href="http://protege.stanford.edu">Protege</a> ontology editor. Full GUI support for the distributed version control management with pull, push, commit, revision graph, history and everything you would expect from a modern version control system.</td></tr>
    <tr><td><a href="learn?page=TuProlog&project=hypergraphdb">TuProlog</a></td><td>Integration with the TuProlog interpreter for reasoning over hypergraphs through Prolog.</td></tr>
    <tr><td><a href="learn?page=XmlSchema&project=hypergraphdb">XmlSchema</a></td><td>Implementation of the XML Schema standard within the HyperGraphDB type system.<em>[incomplete]</em></td></tr>
    <tr><td><a href="learn?page=NeuralNets&project=hypergraphdb">Feedforward Neural Nets</a></td><td>Implementation for a feed-forward 3-layer neural net as a hypergraph</td></tr>
    <tr><td><a href="learn?page=DataFlow&project=hypergraphdb">Distributed Dataflow</a></td><td>Flow-based programming in Java based on a HyperGraphDB representation and using its P2P framework.<em>[unreleased]</em></td></tr>
  </tbody>
</table>
	      
  All those components are implemented as 
  <a href="learn?page=HyperGraphDBApplications&project=hypergraphdb">HyperGraphDB Applications</a>