---
layout: single
title: Performance
description: "Elastiknn Performance"
permalink: /performance/
classes: wide
---

## Method

These results were produced by running elastiknn against the [ann-benchmarks](https://github.com/erikbern/ann-benchmarks) fashion-mnist-784-euclidean dataset on an AWS EC2 r6i.4xlarge instance, using the ann-benchmarks harness that used to live in this repository. That harness has since been removed, so the numbers below are a historical snapshot from that run and are not reproduced by CI. Note also that the upstream ann-benchmarks project is no longer maintained.

## Results

### Fashion MNIST

<!-- Using base64 here to avoid messing with image URLs -->
<img src="data:image/png;base64, {% include_relative performance/fashion-mnist/plot.b64 %}" width="600px" height="auto"/> 

{% include_relative performance/fashion-mnist/results.md %}

## Comparison to Other Methods

If you need high-throughput nearest neighbor search for batch jobs, there are many faster methods.
When comparing Elastiknn performance to these methods, consider the following:

1. Elastiknn executes entirely in the Elasticsearch JVM and is implemented with existing Elasticsearch and Lucene primitives.
   Many other methods use C and C++, which are generally faster than the JVM for pure number crunching tasks.
2. Elastiknn issues an HTTP request for _every_ query, since a KNN query is just a standard Elasticsearch query.
   Most other methods operate without network I/O.
3. Elastiknn stores vectors on disk and uses zero caching beyond the caching that Lucene already implements.
   Most other methods operate entirely in memory.
4. Elastiknn scales horizontally out-of-the-box by adding shards to an Elasticsearch index.
   Query latency typically scales inversely with the number of shards, i.e., queries on an index with two shards will be 2x faster than an index with one shard.
   Few other methods are this simple to parallelize.

