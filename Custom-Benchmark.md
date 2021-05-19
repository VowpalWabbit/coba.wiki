The heart of coba is being able to define benchmarks in separate, configurable files. This makes it easy to share benchmarks and version them when running experiments. Before we dive into the benchmark configuration file we're going to start with the high level concept behind the format we provide.

# Pipelines

At a high level the benchmark configuration file defines a collection of pipelines. Pipelines are created from sequences of:
1. Source pipes -- always go at the beginning of pipelines
2. Transformation pipes -- always follow a source pipe or another transformation pipe

# Configuration File

With the idea of pipelines in mind the goal of a benchmark configuration file can be seen as simply defining a collection of pipelines that produce simulations.

To make this concrete let's take a quick look at a very simple configuration file.

```json
{
    "simulations": [ { "OpenmlSimulation": 3 } ]
}
```

There are a couple of things to note here. First, the entire simulation file should always be a single JSON object. Second, the "simulations" property is special and should always contain a collection of pipeline definitions for our simulations. The "OpenmlSimulation" pipe is a source pipe that creates a coba simulation from the given openml data set id.

Taken together the above file then has a single pipeline with openml.org/d/3 as its source and no transformations applied to it. 

The next thing we might want to do is add a few more simulations from openml.org to our file. This can be done easily enough by adding to our pipeline list.

```json
{
    "simulations": [ 
        { "OpenmlSimulation": 3 },
        { "OpenmlSimulation": 6 },
        { "OpenmlSimulation": 8 },
    ]
}
```
## Bulk Definition Syntax
Awesome! But this might get a little wordy if we want to source a lot of openml datasets. Luckily we have notation for bulk pipe creation.

```json
{
    "simulations": [ 
        { "OpenmlSimulation": [3,6,8], "method": "foreach" }
    ]
}
```

## Transformation Syntax

This is great but each of these data sets may be of a different length so it would be nice if we could specify how many examples we want. To do this we can add a "Take" transformation pipe onto our pipelines. It's important to note here the additional list. When defining a pipeline with multiple pipes we need to have a list within a list. The outer list are our pipelines and the inner list are the pipes in each pipeline. All together this looks like:

```json
{
    "simulations": [ 
        [ { "OpenmlSimulation": [3,6,8], "method": "foreach" }, { "Take": 300 } ]
    ]
}
```

## Variable Syntax

There is one last piece convenience syntax provided for benchmark definitions, variables. It is possible to define a variable which refers to pipes or collections of pipes. We can rewrite our above file using variables. This file is simple, so variables may seem overkill, but they become incredibly useful in more complex benchmarks.

```json
{
    "variables": {
        "$openml": { "OpenmlSimulation": [3,6,8], "method": "foreach" }
    },
    "simulations": [ 
        [ "$openml", { "Take": 300 } ]
    ]
}
```

# Complete List of Simulation Sources

* `{ "OpenmlSimulation": <data_set_id> }`

# Complete List of Simulation Transformations

* `{ "Take": <# of interactions> }` -- reduces a simulation down to a fixed number of interactions
* `{ "Shuffle": <seed to use when shuffling> }` -- shuffles the interactions in a simulation into a different order
* `{ "Sort": [array of context indexes to sort on] }` -- sorts the interactions in a simulation by context values
* `"PCA"` -- transforms all interaction context values in a simulation to their principle component coordinates