The heart of coba is being able to define benchmarks in separate, configurable files. This makes it easy to share benchmarks and version them when running experiments. Before we dive into the benchmark configuration file we're going to start with the high level concept behind the format we provide.

# High-Level Concepts

At a high level the benchmark configuration file defines a collection of pipelines. Pipelines are created from two types of pipes:
1. Source pipes -- always go at the beginning of a pipelines
2. Transformation pipes -- always follow a source pipe or another transformation pipe

All pipes must start with a "source", go through a series of transformations, and produce a "Simulation" by their end.

So, the simplest simulation pipe might be as simple as a source pipe
