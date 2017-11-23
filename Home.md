# Welcome to the Kamal wiki!

Here we keep information that people keep on Wikis.

## Graph representation
In order to provide routing, it is necessary to create a digital representation of the real world. In our case, the "real world" means the road network used to provide routing. Generally, road networks are represented by graphs but how this graph is implemented, its very language specific.

`kamal` uses an [adjacency list](https://www.wikiwand.com/en/Adjacency_list) as `graph` representation mechanism. The graph is represented by a Map of `OSM-node-id` to `Node`, where Node represents metadata associated with that ID. Each `Node` in turn can produce two sequences, `predecessors` and `successors` links. Links can be *uni-directional* or *bi-directional* (i.e. arcs/uni-directional or edges/bi-directional).

There are functions to distinguish between `arcs` and `edges`. Furthermore `edges` are represented as `reversible` links. Thus, calling `predecessors` and `successors` might create `mirror` links as needed. Storing the links like this saves a lot of memory since we only need 1 object to represent a bidirectional connection. Furthermore, both directed and undirected links can coexist without conflicts.

The advantage of this representation is that both Nodes and Links can contain custom metadata that the user can add and query, regardless of the original provider of the graph i.e. mix data sources with mixed Node and Link representations is supported.

## Obtaining OSM Raw Data
At _hiposfer_ we are big fans of Open Street Maps. We rely heavily on OSM raw data to provide routing. Here I will describe the steps that we take at the moment to update our OSM files.

There are many ways to get your hands on OSM data: 

- [Overpass API](http://wiki.openstreetmap.org/wiki/Overpass_API)
  * Download the OSM for a bounding box from a mirror of the OpenStreetMap database
- Planet OSM
  * Regularly-updated copies of the complete OpenStreetMap database
- [Geofabrik Downloads](http://download.geofabrik.de/europe/germany.html)
  * Regularly-updated extracts of continents, countries, and selected cities
- Metro Extracts
  * Extracts for major world cities and their surrounding areas
- Other Sources
  * Additional sources listed on the OpenStreetMap wiki

[Above text taken partially from [Open Street Maps](http://www.openstreetmap.org)]

For the time being we are using _Geofabrik_ to download OSM files for a few cities in Germany, namely Saarland, Freiburg am Breisgau and Hesse (Frankfurt am Main). After downloading, we upload them to Firebase Storage. The _service.routing_ is able to consume an OSM file give an http or https link. On the other hand, after uploading the files to Firebase, it gives us an https link for each of them that we will use.

So, here is a summary:

1. Download files from _geofabrik_
2. Upload them to Firebase Storage
3. Use Firebase links in _service.routing_ to load OSM data

