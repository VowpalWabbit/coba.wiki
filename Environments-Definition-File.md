Coba supports configurable Environment definition files. This makes it easy to share and version environments that you use in your experiments. Before diving into the environment configuration files we're going to start with a few high level concepts.

# Pipelines

The key organizing concept for Environment definitions is a pipeline architecture. Environments are defined using a sequence of operations (pipes).

There are two kinds of pipes:
1. Source pipes -- always go at the beginning of pipelines
2. Filter pipes -- always follow a source pipe or another filter pipe and apply a transformation 

# Variables

Environment definition files support variables so that code doesn't have to be duplicated. Variables refer to pipes and can be placed in any pipeline.

# Definition File

An Environment definition file is simply a collection of variables and pipelines that produce environments.

To make this concrete consider the following very simple configuration file.

```json
{
    "environments": [ { "OpenmlSimulation": 3 } ]
}
```

There are a couple of things to note here. First, the entire definition file should always be a single JSON object. Second, the "environments" property is special and should always contain a collection of pipeline definitions that create environments. The "OpenmlSimulation" pipe is a source pipe that creates a coba SimulatedEnvironment from the given openml data set id.

Taken together the above file then has a single pipeline with openml.org/d/3 as its source and no transformations applied to it. 

The next thing we might want to do is add a few more simulations from openml.org to our file. This can be done easily enough by adding to our pipeline list.

```json
{
    "environments": [ 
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
    "environments": [ 
        { "OpenmlSimulation": [3,6,8], "method": "foreach" }
    ]
}
```

## Transformation Syntax

This is great but each of these data sets may be of a different length so it would be nice if we could specify how many examples we want. To do this we can add a "Take" filter onto our pipeline. When defining a pipeline with multiple pipes we must use a list inside our outer list. The outer list contains the pipelines and the inner list contains the pipes in each pipeline. All together this looks like:

```json
{
    "environments": [ 
        [ { "OpenmlSimulation": [3,6,8], "method": "foreach" }, { "Take": 300 } ]
    ]
}
```

## Variable Syntax

There is one last piece convenience syntax provided for benchmark definitions, variables. It is possible to define a variable which refers to pipes or collections of pipes. We can rewrite our above file using variables. This file is simple, so variables may seem overkill, but they become incredibly useful with more complex environments.

```json
{
    "variables": {
        "$openml": { "OpenmlSimulation": [3,6,8], "method": "foreach" }
    },
    "environments": [ 
        [ "$openml", { "Take": 300 } ]
    ]
}
```

# Complete List of Environment Sources

* `{ "OpenmlSimulation": <data_set_id> }`
* `{ "CsvSimulation": <csv_file_path> } `
* `{ "ArffSimulation": <arff_file_path> } `
* `{ "ManikSimulation": <manik_file_path> } `

# Complete List of Environment Filters

* `{ "Take": <# of interactions> }` -- reduces an environment down to a fixed number of interactions
* `{ "Shuffle": <seed to use when shuffling> }` -- shuffles the interactions in an environment into a random order
* `{ "Sort": [array of context indexes to sort on] }` -- sorts the interactions in an environment by context values
* `{ "Scale": [shift_type, scale_type] }` -- useful for preconditioning Environment contexts (e.g., `{ "Scale": ["min","minmax"] } `) 
* `"Binary"` -- converts continuous rewards to binary by making the highest reward 1 and all other rewards 0 for each interaction
* `{ "Impute": [<"mean","median","mode">]` -- impute missing values in interactions using the given statistic for each column
* `{ "Cycle": <interaction index to start cycling on> } -- useful for testing a CB algorithms sensitivity to a non-stationary shock