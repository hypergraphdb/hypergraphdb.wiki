# System Requirements

* Java 6+
* Unix/Linux, Windows and Mac

# Downloads

## Latest Release - 1.3

The distribution is available as a zip or tar.gz archive. It contains all core components, API documentation and sources. From now, the default storage engine will be completely Java-based so no native libraries are needed or bundled with the distribution.

**Maven users, please see below.**

<a class="readmore" href="learn?page=ReleaseNotesOnePointThree&project=hypergraphdb">Change List</a> (from 1.2)

<p class="boxDownloadWin">				
   <a href="http://hypergraphdb.org/files/hgdbdist-1.3-final.zip" class="linksDownload">hgdbdist-1.3-final.zip</a>
</p>

<p class="boxDownloadLin">
    <a href="http://hypergraphdb.org/files/hgdbdist-1.3-final.tar.gz" class="linksDownload">hgdbdist-1.3-final.tar.gz</a><br/>	 
</p>
              
## Previous Release - 1.2

<a class="readmore" href="learn?page=ReleaseNotesOnePointTwo&project=hypergraphdb">Change List</a> (from 1.1)

<p class="boxDownloadWin">				
   <a href="http://hypergraphdb.org/files/hgdbdist-1.2-final.zip" class="linksDownload">hgdbdist-1.2-final.zip</a>
</p>

<p class="boxDownloadLin">
    <a href="http://hypergraphdb.org/files/hgdbdist-1.2-final.tar.gz" class="linksDownload">hgdbdist-1.2-final.tar.gz</a><br/>	 
</p>

## Maven Repository

HyperGraphDB is also available from the following Maven repository:http://hypergraphdb.org/maven. You can configure it like this:<pre style='font-size: 12px;'><code> 
    &lt;repositories&gt;
      &lt;repository&gt;
        &lt;id&gt;hypergraphdb&lt;/id&gt;
        &lt;url&gt;http://hypergraphdb.org/maven&lt;/url&gt;
      &lt;/repository&gt;
    &lt;/repositories&gt;
</code></pre>
Add the relevant dependencies (minimal set of components with BerkeleyDB JE storage):
<pre style='font-size: 12px;'><code> 
    &lt;dependency&gt;
        &lt;groupId&gt;org.hypergraphdb&lt;/groupId&gt;
        &lt;artifactId&gt;hgdb&lt;/artifactId&gt;
        &lt;version&gt;1.3&lt;/version&gt;
    &lt;/dependency&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.hypergraphdb&lt;/groupId&gt;
        &lt;artifactId&gt;hgbdbje&lt;/artifactId&gt;
        &lt;version&gt;1.3&lt;/version&gt;
    &lt;/dependency&gt;
</code></pre>
## Release - 1.1

The archives below contain source, binaries, native dependencies and javadocs for the respective major platform. For other downloads, including patched binaries and application component binaries, please visit the <a href="http://code.google.com/p/hypergraphdb/downloads/list">Google download area</a>. 

<p class="post-footer align-left">					
    <a class="readmore" href="learn?page=ReleaseNotesOnePointOne&project=hypergraphdb">Change List</a> (from 1.0)
</p>                
<p class="boxDownloadWin">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.1.zip" class="linksDownload">hypergraphdb-1.1.zip</a>
</p>

<p class="boxDownloadLin">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.1.tar.gz" class="linksDownload">hypergraphdb-1.1.tar.gz</a><br/>	 
</p>

<p class="boxDownloadMac">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.1-macos.tar.gz" class="linksDownload">hypergraphdb-1.1-macos.tar.gz</a><br/>
</p>
                
<h3>Release 1.0</h3>
<p class="boxDownloadWin">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.0.zip" class="linksDownload">hypergraphdb-1.0.zip</a>
</p>

<p class="boxDownloadLin">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.0.tar.gz" class="linksDownload">hypergraphdb-1.0.tar.gz</a><br/>	 
</p>

<p class="boxDownloadMac">
    <a href="http://hypergraphdb.org/files/hypergraphdb-1.0-macos.tar.gz" class="linksDownload">hypergraphdb-1.0-macos.tar.gz</a><br/>
</p>

<p class="post-footer">					
    License <a href="http://www.gnu.org/licenses/lgpl.html">LGPL</a>
</p>
