As we mentioned in the [Routing Overview](https://github.com/hiposfer/kamal/wiki/Routing-Overview) there are several steps required in order to provide routing information. Routing can be a very complex process, thus the performance of each step is as important as the result.

For your convenience `kamal` provides a [benchmark](https://github.com/hiposfer/kamal/blob/master/resources/benchmark.txt) of the algorithms heavily used in routing. Those are:
- find nearest neighbor based on [latitude longitude] information
- shortest path between origin and destination

Of course a benchmark is useless if there would be nothing to compare against, thus `kamal` also computes the time required for different conditions. For example: 
- routing in a graph with a single [connected component](https://www.wikiwand.com/en/Connected_component_(graph_theory))
- finding the nearest neighbor using a brute force search.

# Running them yourself

`lein test :benchmark`

this will print the results to your terminal. If you want to save them in a file you can do (on Linux) `lein test :benchmark > resources/benchmark.txt`

# Notes

Benchmarks dont prove anything !

The performance of your algorithms under real world conditions will probably widely vary on each execution, since then you will have multi-threads, exceptions recovery, external services competing for resources, etc. However if you dont benchmark it, you will never know if your changes are actually improving the performance or not. 