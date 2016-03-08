The overall project is called CortextualOpen, and it is broken into sub-projects to support specific pieces of the [Project Vision](http://www.delphor.net/#!cortextual-open/c6kj).

The Project Vision Describes four components of CortextualOpen, each of which is designed to be a standalone project:

+ Delphor/Sense [Repo](https://github.com/delphornet/Sense) and project [Roadmap](http://www.delphor.net/#!sense/hlpq9)
+ Delphor/Ingest [Repo](https://github.com/delphornet/Ingest) and project [Roadmap](http://www.delphor.net/#!ingest/topnc)
+ Delphor/Enrich [Repo](https://github.com/delphornet/Enrich) and project [Roadmap](http://www.delphor.net/#!enrich/pb82z)
+ Delphor/Viz [Repo](https://github.com/delphornet/Viz) and project [Roadmap](http://www.delphor.net/#!visualize/v6diw)

More information is available on the [Project Vision](http://www.delphor.net/#!cortextual-open/c6kj) page of the Delphor website.

## Roadmap Organization and Management ##

The Project Roadmap is organized around layers of functionality, each sub-project and by a requirements level. 

The layers in each sub-project are defined as:

1. Basic frameworks (Sense, Ingest, Enrich, Viz) that can load transforms/routines 
2. Standard Dimple/Socket interfaces
3. Basic tools to load (for demonstration) morphing to extended basic tools
4. Administration of the chain
5. Specialty Tools


High level feature requirements are defined on the Delphor website on the product page for each product, Functional Requirements and Components are managed here.  

+ Level
	+ Feature (F)
	+ Functional Requirement (FR)
	+ Component (C)

Any feature, functional requirement, or component has a syntax number, and this Number has a syntax, so:

*DS4Bii*

+ "OS" - Delphor/Sense
+ "4" - Feature 4 of Delphor/Sense
+ "B" - Functional Requirement B of Feature 4
+ "ii" - Component 2 of FR B

If you would like to propose a feature, please contact one of the project managers.

## Product Features Roadmap ##

### Delphor/Sense [Repo](https://github.com/delphornet/Sense) and Project [Roadmap](http://www.delphor.net/#!sense/hlpq9) ###

*Features*

+ Feature DS1: Plug-n-Play Collector (Software)
	+ Functional Requirement DS1A: a software sensor that can be downloaded and configured to collect data from an API or network (IP) address
		+ *Component DS1Ai: ability to listen to a defined network*
			+ **Status: Complete**
		+ *Component DS1Aii: ability to configure generic connection to a REST API*
		+ *Component DS1Aiii: ability to configure subscription to RSS feed*
+	Feature DS2: Plug-n-Play Collector (Hardware)
	+	Functional Requirement OS2A: instantiate the software sensor capabilities in a plug-n-play hardware device
		+ *Component DS2Ai: toolset to load software sensors onto hardware*
		+ *Component DS2Aii: physical hardware interface controllers*
+ Feature DS3 – Collect netflow
	+ Functional Requirement DS3A: collect netflow
		+	*Component DS3Ai: softflowd netflow V5 collector*
			+	**Status: complete**
		+	Component DS3Aii: netflow V9 collector
+	Feature DS4 – Collect raw PCAP
	+	Functional Requirement OS4A: collect raw pcap
		+	Component DS4Ai: raw pcap collection
		+	Component DS4Aii: raw pcap compression
+	Feature DS5: Support deep packet inspection
+	Feature DS6: standard syndication interface “dimple”
	+	Functional Requirement DS6A: publish collected data streams to Delphor/Ingest
	+	Functional Requirements DS6B: ability to describe data structure, formatting, and type through standard tuple structure
+	Feature DS7: data compression to support syndicated sensing and ingestion
+	Feature DS8: OpenSense service broadcast
	+	Functional Requirement DS8A: ability to broadcast location and configuration of a specific named sensor
+	Feature DS9: distributed OpenSense registry
	+	Functional Requirement DS9A: a distributed service registry to support OpenSense service registration and discovery
	+	Functional Requirement DS9B: a distributed policy enforcement service to enforce service access and use policy

### Delphor/Ingest [Repo](https://github.com/delphornet/Ingest) and Project [Roadmap](http://www.delphor.net/#!ingest/topnc) ###

*Features*

+	Feature DI1: Ingest Delphor/Sense data 
	+	Functional Requirement DI1A: unpack netflow
		+	Component DI1Ai: unpack netflow V5
			+	**Status: complete**
	+	Functional Requirement DI1B: unpack raw PCAP
+	Feature DI2: Organize ingested data into arrays for analysis 
	+	Functional Requirement DI2A: create arrays for analysis of netflow
		+	Component DI2Ai: Array 0: Basic Flow Counts
			+	**Status: complete**
		+ Component DI2Aii: Array 1: Destination Port Counts, by flows and bytes
			+ **Status: complete**
		+ Component DI2Aiii: Array 2: Source Port Counts, by flows and bytes
			+ **Status: complete**
		+	Component DI2Aiv: Array 3:Destination IP Counts, by flows and bytes
			+	**Status: complete**
	+	Functional Requirement DI2B: ability to perform basic transforms into standard tuples
+	Feature DI3: Consume Delphor/Sense data through standard “socket”
	+	Functional Requirement DI3A: ability to consume inbound tuples
	+	Functional Requirement DI3B: ability to understand data structure, formatting, and type through standard tuple structure
+	Feature DI4: publish interface to feed arrays and curated data to Delphor/Enrich through standard “dimple”
	+	Functional Requirement DI4A: publish interface to feed arrays and curated data to Delphor/Enrich as an IP service
	+	Functional Requirements DI4B: ability to describe data structure, formatting, and type through standard tuple structure
+	Feature DI5: Delphor/Ingest service broadcast
	+	Functional Requirement DI5A: ability to broadcast location and configuration of a specific named ingest service
+	Feature DI6: distributed Delphor/Ingest registry
	+	Functional Requirement DI6A: a distributed service registry to support Delphor/Ingest service registration and discovery
	+	Functional Requirement DI6B: a distributed policy enforcement service to enforce service access and use policy
+	Feature DI7: ingest and curate raw PCAP
	+	FR DI7A: ingest raw PCAP
	+	FR DI7B: unpack raw PCAP
	+	FR DI7C: create raw PCAP arrays for feed to Delphor/Enrich
+ Feature DI8: ingest and curate deep packet inspection
	+	FR DI8A: ingest raw deep packet inspection
	+	FR DI8B: unpack raw deep packet inspection
	+	FR DI8C: create raw deep packet inspection arrays for feed to Delphor/Enrich

### Delphor/Enrich [Repo](https://github.com/delphornet/Enrich) and project [Roadmap](http://www.delphor.net/#!enrich/pb82z) ###

*Features*

+	Feature DE1: Ability to consume inbound ingested streams from the socket
	+	Functional Requirement DE1A: ability to unpack the streams and load them into the enrichment topology
		+	Component DE1Ai: Apache Storm spout for reading in streams
			+	**Status: complete**
+	Feature DE2: Streaming framework for loading topologies
	+	Functional Requirement DE2A: Ability to develop and apply specific enrichment ontologies in Apache Storm/Streamparse
		+	Component DE2Ai: Streamparse
			+	**Status: complete**
+	Feature DE3: Basic statistical enrichment
	+	Functional Requirement DE3A: Apply basic statistical functions from the scipy library
		+	Component DE3Ai: Simple traffic counts
			+	**Status: complete**
		+	Component DE3Aii: Calculate the Proportions of Inbound vs. Outbound flows
			+	**Status: complete**
		+	Component DE3Aiii: Calculate skewness of the stream distribution
			+	**Status: complete**
		+	Component DE3Aiv: Calculate kurtosis of the stream distribution
			+	**Status: complete**
+	Feature DE4: Basic machine learning enrichment
	+	Functional Requirement OE4A: Develop a library of machine learning enrichments
		+	Component DE4Ai: Nearest neighbor clustering
+	Feature DE5: Consume Delphor/Ingest data through standard “socket”
	+	Functional Requirement DE5A: ability to consume inbound tuples
	+	Functional Requirement DE5B: ability to understand data structure, formatting, and type through standard tuple structure
+	Feature DE6: publish interface to feed arrays and curated data to Delphor/Viz through standard “dimple”
	+	Functional Requirement DE6A: publish interface to feed arrays and curated data to Delphor/Viz as an IP service
	+	Functional Requirements DE6B: ability to describe data structure, formatting, and type through standard tuple structure
+	Feature DE7: Delphor/Enrich service broadcast
	+	Functional Requirement DE7A: ability to broadcast location and configuration of a specific named enrichment service
+	Feature DE8: distributed Delphor/Enrich registry
	+	Functional Requirement DE8A: a distributed service registry to support Delphor/Enrich service registration and discovery
	+	Functional Requirement DE8B: a distributed policy enforcement service to enforce service access and use policy

### Delphor/Viz [Repo](https://github.com/delphornet/Viz) and project [Roadmap](http://www.delphor.net/#!visualize/v6diw) ###

+	Feature DV1: A visual language construct that allows for the application of different visualization models to Delphor/Enrich streams
	+	Functional Requirement DV1A: Assign encoded visual symbols to specific enriched attributes 
		+ Component DV1Ai: Framework for deconstructing streams into component parts for emission into the visualization
			+ **Status: complete**
+	Feature DV2: A simple visualization interface that encodes the Delphor/Enrich streams into a simple color plot: “Close Encounters of the Data Kind”
	+ Functional Requirement DV2A: Convert enriched streams into a streaming color plot for sparse pattern recognition
		+	Component DV2Ai: A Hilbert Space Filling curve plot to support plotting data feeds onto a map
			+	**Status: complete**
		+	Component DV2Aii: Normalize enrichment values to RGBA color scheme
			+	**Status: complete**
		+ Component DV2Aiii: Image generation based on the first two components
			+ **Status: complete**
+	Feature DV3: An immersive visualization where enriched data are visualized as “objects” in a “Virtual World”
	+	Functional Requirement DV3A: A capability to load enriched data objects into the virtual world
		+ Component DV3Ai:  A game engine running inside of a Delphor component
		+ Component DV3Aii: Connect the game engine to the inbound “socket”
	+	Functional Requirement DV3B: A game mesh for the virtual world
		+	Component DV3Bi: Initial game mesh design, including physics, world construction
	+	Functional Requirement DV3C: An object library for the virtual world that describes enriched data objects
		+	Component DV3Bii: Initial game objects to represent OpenEnrich enriched data streams
	+	Functional Requirement DV3D: Basic user interface / player management
+	Feature DV4: Basic Stats View
	+	Functional Requirement DV4A: Graphical statistical visualizations
		+	Component DV4Ai: Distribution plot with analytical annotations
		+	Component DV4Ai: Histogram plot with analytical annotations
	+	Functional Requirement DV4B: Statistical reports
		+	Component DV4Bi: Basic descriptive statistical report
+	Feature DV5: Consume Delphor/Enrich data through standard “socket”
	+	Functional Requirement DV5A: ability to consume inbound tuples
	+	Functional Requirement DV5B: ability to understand data structure, formatting, and type through standard tuple structure
+	Feature DV6: Delphor/Viz service broadcast
	+	Functional Requirement DV6A: ability to broadcast location and configuration of a specific named enrichment service
+	Feature DV7: distributed Delphor/Viz registry
	+	Functional Requirement DV7A: a distributed service registry to support OpenEnrich service registration and discovery
	+	Functional Requirement DV7B: a distributed policy enforcement service to enforce service access and use policy
+	Feature DV8: Extended / Automated Pattern recognition capability
	+	Functional Requirement DV8A: Ability to apply pattern recognition libraries to the CloseEncounters visualization (DV2)
		+	Feature DV8Ai: OpenCV pattern recognition applied to DV2