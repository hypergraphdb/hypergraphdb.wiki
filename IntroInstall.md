# HyperGraphDB Installation

## Installation and Deployment

This page describes the installation of HyperGraphDB from an official release package. If you would like to build and install the system directly from source, please refer to the [Installing from Source](CompilationAndDeployment) page. Note that every official release comes with source code, so it is always possible to examine the code, experiment, and apply patches if need be.

HyperGraphDB provides an embedded database library that you can use to create and manage databases in your application. With HyperGraphDB, there is no client/server communication layer, however, it is possible to create distributed databases with additional peer-to-peer (P2P) libraries. HyperGraphDB manages databases through its underlying storage mechanism, specifically Oracle's Berkeley DB (standard edition). HyperGraphDB supports both Berkeley DB's native C interface as well as the Java Edition (JE). The default storage implementation is JE, which performs even better than the native for small to moderate datasets. If you would like to use the native version, then Berkeley DB's native (JNI) library must be included in the system path of your application.

## Getting HyperGraphDB with Maven

All HyperGraphDB modules and dependencies are managed in a Maven repository located at <a href="http://www.hypergraphdb.org/maven" target="_blank">http://www.hypergraphdb.org/maven</a>. To link HyperGraphDB to your project through Maven:

Add the HyperGraphDB repository to your pom:
```
 <repositories>
    <repository>
      <id>hypergraphdb</id>
      <url>http://hypergraphdb.org/maven</url>
    </repository>
  </repositories>
```
Add the relevant dependencies (minimal set of components with BerkeleyDB JE storage):
```
    <dependency>
    	<groupId>org.hypergraphdb</groupId>
    	<artifactId>hgdb</artifactId>
    	<version>1.3</version>
    </dependency>
    <dependency>
    	<groupId>org.hypergraphdb</groupId>
    	<artifactId>hgbdbje</artifactId>
    	<version>1.3</version>
    </dependency>
```

## Downloading and Installing HyperGraphDB

All official release packages are located at the [HyperGraphDB download page](http://hypergraphdb.org/downloads).

HyperGraphDB releases are distributed in compressed archive files  (`.tar.gz` for Unix platforms and `.zip` for Windows). To install a distribution, just unzip the archive into a directory of your own choosing.

### Distribution Archive Content

The unzipped archive contains the following (where ${version} stands for the current version of this distribution):

| `readme.html`          | General information about the HyperGraphDB disribution. |
|:-----------------------|:--------------------------------------------------------|
| `LicensingInformation` | The HyperGraphDB license conditions.                    |
| `lib/hgdb-${version}.jar`     | Core HyperGraphDB library. You need a storage implementation in your classpath in addition to this jar. |
| `hgdbp2p-${version}.jar`           | Additional peer-to-peer functionality.                  |
| `hgbdbje-${version}.jar`         | Storage implementation based on BerkeleyDB Java Edition. You need the je-${jeversion}.jar in your classpath as well. |
| `je-${jeversion}.jar`         | The BerkeleyDB Java Edition.                            |
| `smack-3.1.0.jar`         | P2P XMPP library needed for the HyperGraphDB peer-to-peer framework. |
| `smackx-3.1.0.jar`         | P2P XMPP library extensions needed for the HyperGraphDB peer-to-peer framework. |
| `apidocs/`             | API documentation in HTML format - each component has its own folder, hgdb for the core library (you'd mostly need to consult this), p2p for the peer-to-peer framework etc.|
| `src/`                 | The source code used to create the release package. Again each component is in its own subfolder. |
| `ThirdPartyLicensing/` | Licensing information for HyperGraphDB dependencies, notably Oracle's Berkeley DB Standard Edition. |

## Deploying Applications

In total, the HyperGraphDB library consists of its own JAR files, Berkeley DB's `je-${jeversion}` file and optionally the third-party JAR files for peer-to-peer communication. The specific JARS required by your application depend on the deployment scenario.

### Configuration

As an embedded database, HyperGraphDB does not require any configuration outside of a few parameters that you can set at runtime. In fact, only a directory location where data will be stored is required. However, when deploying a node within a distributed environment, you will need to extra configuration depending on your particular deployment scenario. For more information, consult the DistributedHyperGraph Creating Distributed Databases] topic.

You configure HyperGraphDB by setting parameters to a [HGConfiguration](http://www.hypergraphdb.org/docs/javadoc/org/hypergraphdb/HGConfiguration.html) instance before opening a database. One important parameter there is the storage implementation (see `setStoreImplementation` method). By default, BerkeleyDB JE is used. You can also specify a different implementation class as a command line parameter:

-Dorg.hypergraphdb.storage.HGStoreImplementation=org.hypergraphdb.storage.bdb.BDBStorageImplementation

The above will force HyperGraphDB to use the BerkeleyDB native implementation.


[Next - Creating a Database >>](IntroDBCreate)