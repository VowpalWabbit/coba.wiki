Coba supports high-level configuration via a `.coba` configuration file. Here is an example of a configuration file:

```json
{
    "api_keys"  : { "openml": null },
    "cacher"    : { "DiskCacher"  : "~/.coba_cache/" },
    "logger"    : { "IndentLogger": "Console" },
    "experiment": { "processes": 1, "maxtasksperchild": null, "chunk_by":"source"}
}
```

# Search Paths

Coba looks for configuration files in three locations:
1. Home directory
2. Current working directory
3. Directory of benchmark run script

If a configuration file is found in more than one directory then configurations are applied in a cascading manner.

# Cacher

There are three types of cachers provided by coba out of the box:
1. `"NoneCacher"`
2. `"MemoryCacher"`
3. `{"DiskCacher": "directory_path" }`

Enabling caching is convenient if you are using Openml sources so that you don't have to re-download data sets every time. By default coba sets caching to `"NullCacher"` which means nothing is cached. If you desire to cache to your hard drive you'll need to be sure set caching to `"DiskCacher"` and provide a path to a directory on your hard drive. If the directory doesn't exist coba will create it for you automatically.

# Logger

There are three  types of loggers provided by coba:
1. `"NullLogger"`
2. `{ "BasicLogger": <either "Console" or {"Disk": "file_path" } > }`
3. `{ "IndentLogger": <either "Console" or {"Disk": "file_path" } > }`

You can specify `"Disk"` if you'd like coba to write its logs to a file vs console. The `"BasicLogger"` is a simple flat logger that writes logs events to file immediately in a flat list. This is useful if you want to parse the log files in a computer program. The `"IndentLogger"` is meant to be more human readable and indents tasks to make organization of subtasks and run-times more obvious. By default coba uses `"IndentLogger"` with `"Console"`.

# Benchmark

The benchmark configuration determines how benchmarks are evaluated and supports the following properties:

* `"processes": >=1` -- how many processes to use during evaluation
* `"maxtasksperchild": >=0 ` -- how many simulations in a process before restarting the process (useful to protect against memory leaks)
* `"chunk_by": <"source","task">` -- how to chunk simulations and learners when passing to processes (only matters when using more than 1 process)

You can define how many processes you'd like to use and how you'd like to batch work when evaluating an experiment. For example, imagine you have a very resource intensive simulation source in your Environments then you'd likely want to group by 'source' so that source is only loaded one time and all simulations and learners are evaluated on it before unloading it. On the other hand, if you have a resource intensive Learner you'd likely want to group by 'task' so that your learner will run in parallel on all simulations regardless of their source.