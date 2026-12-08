# Distributed caching technique: Deterministic distribution of requests

Caching in distributed systems reduces the latency of read access and improves the availability of the system. Caching becomes increasingly relevant, especially during a network partition, when the upstream dependencies are down for a few minutes to sometimes hours, and the cache lets the application continue to function.

The effectiveness of caching is determined by two factors. First, cache hit rate: the portion of the total number of requests for which the cache delivered the value, as opposed to the underlying system it was fronting. Second, the staleness of a cached value. A stale value for a key, when delivered for a long time, is not a great customer experience. Imagine your delivery driver has been shown as 10 minutes away for the last 5 minutes, but is actually stuck in a traffic jam and won't arrive at the time shown to you.

There are several ways to evict an entry from the cache. The basic way to do it is to use TTL (time to live): the time after the put at which the cache entry will expire. If you keep the TTL small, the cache hit rate reduces. If you keep it large, let's say 30 minutes, while your cache hit rate improves, your application delivers stale values for a long time and the trust fades away.

While some applications would keep the TTL value large, for instance, video segments in a CDN for a Netflix movie, applications in which a resource gets frequent updates would require TTL values to be small while still keeping the cache hit rate as high as possible.

Let's suppose we have a managed service in the cloud to provide a key value data storage solution. The system is composed of three layers:

- The web service is a frontend layer that takes in put, get, and delete requests from the users, alongside providing access and traffic shaping functions.
- The key value service layer exposes database functions such as get, put, and delete.
- The key value store is made up of storage nodes where the data is actually stored and replicated.

```mermaid
flowchart TB
    LW["Web service"]:::layer
    W1["Node 1"]
    W2["Node 2"]
    W3["Node 3"]
    W4["Node 4"]
    LS["Key value service"]:::layer
    S1["Node 1"]
    S2["Node 2"]
    S3["Node 3"]
    S4["Node 4"]
    LD["Key value store"]:::layer
    D1["Node 1"]
    D2["Node 2"]
    D3["Node 3"]
    D4["Node 4"]
    LW ~~~ LS ~~~ LD
    W1 -->|K1| S2
    W3 -->|K1| S4
    W2 -->|K2| S1
    W4 -->|K3| S3
    S2 -->|K1| D3
    S4 -->|K1| D3
    S1 -->|K2| D2
    S3 -->|K3| D4
    S1 ~~~ D1
    classDef layer fill:none,stroke:none,font-weight:bold
    linkStyle 2,3,6,7 stroke:#2b6fd6,stroke-width:3px
```

We begin with the state of the system in which no caching is applied. A request for getting a value for a key comes in, and a random node in the web service layer accepts it. The node in the web service layer forwards the request to a node in the key value service, chosen fairly at random. The key value service, upon receiving the request, would determine the right partition for the key and the node in the key value store keeping that partition, and then forward the request to get the value.

***Let's say we install a local cache in all the nodes in the key value service.*** The cache would store the value of the key, which will expire after the configured TTL. We know that the requests to the nodes in the key value service are delivered randomly. Let's say that there are 10 (super performant) nodes and 100,000 requests/sec. The amortized distribution to each node would be 10K requests/sec. A segment of these requests in a single second is for the same set of keys. We could say, in such a scenario, that the cache hit rate would be fairly high (I don't have a number, but it's reasonable to assume). If we increase the nodes from 10 to 100, then with each node receiving a fraction of the original requests, close to 1,000/sec per node, the cache hit rate reduces (drastically, maybe).

A cache is not a cheap component to configure and operate. It comes with its own set of challenges. A cache consumes memory to keep its contents, uses computing power to execute the configured eviction policy, and the operations team investigates the logs of one more component when looking into an issue.

Because we are changing the guarantees within the system in a positive direction by introducing a new component, modifications to the process of each function are not discouraged. All alternatives must be considered, especially when the service is distributed and resources are shared.

When looking into a solution, it is useful to take a problem from the domain and attempt to map it to problems in a familiar domain, to see if you can take solutions from it and apply them to the current domain.

Let's recap what is happening. The cache hit rate is degrading because the high volume of requests in a large cluster is routed randomly, but fairly, to a different node each time. If two requests with the same key are routed to a predictable node in the cluster, then the cache hit rate would improve. If we could do this, the only problem then would be to deal with the staleness of the contents. Does the idea seem familiar to you? Does it not sound like we have a hash table data structure in hand, where a key is hashed predictably to a bucket?

A hash table is a data structure that is initialized with a fixed set of buckets, each of which is a linked list to store the key value pairs. Different keys could hash to the same bucket, at which point the linked list attached to that bucket is traversed to access the element with the given input key. The amortized time complexity is O(1) for this data structure, with a worst-case time of O(n). Imagine each of the nodes in the cluster of the key value service is a bucket, and the request to access an element is routed to a node based on the hash value of the key in the input. The cache installed locally in the node would return the stored value.

```mermaid
flowchart TB
    LR0["Incoming requests"]:::layer
    R1(("K1"))
    R2(("K2"))
    R3(("K1"))
    R4(("K3"))
    LW["Web service"]:::layer
    W1["Node 1"]
    W2["Node 2"]
    W3["Node 3"]
    W4["Node 4"]
    LS["Key value service"]:::layer
    S1["Node 1"]
    S2["Node 2"]
    S3["Node 3"]
    S4["Node 4"]
    LD["Key value store"]:::layer
    D1["Node 1"]
    D2["Node 2"]
    D3["Node 3"]
    D4["Node 4"]
    LR0 ~~~ LW ~~~ LS ~~~ LD
    R1 --> W1
    R2 --> W2
    R3 --> W3
    R4 --> W4
    W1 -->|K1| S2
    W3 -->|K1| S2
    W2 -->|K2| S1
    W4 -->|K3| S3
    S2 -->|K1| D3
    S1 -->|K2| D2
    S3 -->|K3| D4
    W4 ~~~ S4
    S1 ~~~ D1
    classDef layer fill:none,stroke:none,font-weight:bold
    linkStyle 3,5,7,8,11 stroke:#2b6fd6,stroke-width:3px
```

In a hash table data structure, a request is routed to a bucket using the following formula.

```
computeHash(key, n) = hash(key) % n

n -> number of buckets
```

As the number of buckets increases or decreases, the entire hash table has to be rearranged and its contents will have to be moved. It is not practical to use this formula in a large-scale distributed system, where failure is as certain as the reliability the system provides, although far less frequent. Nodes are going to join and leave, and the cluster is going to scale up and down. We can ensure that the movement is minimal through the use of [consistent hashing](https://en.wikipedia.org/wiki/Consistent_hashing).

As nodes are added to and removed from the consistent hashing ring, only the keys in the portion of the ring between the added or removed node and one of its neighbors have to move.

This is one of the ways we could do distributed hashing in a large-scale distributed system. As you can see, sometimes, to bring in changes for the better, we should consider modifying smaller moving parts to gain bigger returns. I hope this post helps you.
