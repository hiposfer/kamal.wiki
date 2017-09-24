This is an introduction guide to people who are not familiar with Routing but would like to use this project for whatever means they see fit.

As per [Wikipedia](https://en.wikipedia.org/wiki/Routing)
> Routing is the process of selecting a path for traffic in a network, or between or across multiple networks. Routing is performed for many types of networks, including circuit-switched networks, such as the public switched telephone network (PSTN), computer networks, such as the Internet, as well as in networks used in public and private transportation, such as the system of streets, roads, and highways in national infrastructure.

In our case we are focusing on routing on Road networks such as the ones provided by Open Street Maps. Nevertheless, none of the algorithms are specific to it and could be used in many other areas.

Routing in Road networks requires the transformation from real world data to a mathematical representation and backward. It can be roughly described by the following steps:
- get an origin and destination address
- transform that address into *latitude, longitude* pairs. Example: origin: *33.9015, -118.3592*; destination: *34.1612, -118.12109*
- find the closest point to origin and destination in the graph representation of the road network [wiki](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))
- perform a shortest path computation between the origin and destination *nodes*
- transform the path into a set of instructions that a program can use for [navigation](http://wiki.openstreetmap.org/wiki/Routing)

I hope this small introduction helped you understand better the code that we have and how to use it.

Happy contributing !

notes:
- We dont provide a service to find out the coordinates of an address, but our friends at [Mapbox](https://www.mapbox.com/api-documentation/#response-object) do. 