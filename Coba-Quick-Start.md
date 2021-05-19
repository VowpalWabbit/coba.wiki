To help new users get started quickly we've provided an [example project](https://github.com/VowpalWabbit/coba/tree/master/examples) in our repo. 

It might seem like a lot at first but we'll walk you through each piece of it and promise it isn't as scary as it looks at first.

# Running your first benchmark

1. To start we assume that you have your own copy of the example directory locally. You can download just the example directory [here](https://downgit.github.io/#/home?url=https://github.com/VowpalWabbit/coba/tree/master/examples).

2. Once you have your own local copy of the example directory open up your preferred command line tool and navigate to the directory.

      [[images/navigate.png|width=300px]]

3. Next we need to make sure you have all the dependencies required for this example. We've provided a conda environment file that will install these dependencies via `conda env create -f environment.yml`. Once you've created the environment run `conda activate coba_example` to activate it.

      [[images/conda_create.png|width=550px]]

4. Now you're ready to run the example benchmark. Type `python bakeoff.py` into your command line and watch the magic.

      [[images/first_benchmark.png|width=550px]]

5. Once the benchmark finishes running you should see the following simple matplotlib plot summarizing the results.

      [[images/first_plot.png|width=700px]]

6. This is just the tip of the iceberg. Once you're done looking at the plot feel free to close it. All the important data has already been saved. Further down we'll talk about more advanced analysis, but before we do that we'd like to take a brief moment to talk about everything that just happened when you ran the bakeoff script.

# What just happened?

7. When you ran the bakeoff script several things happened in the following order:
    1. Coba looked in several search paths for a `.coba` file to configure how it runs (look at the .coba file in the project)
    2. Coba opened up the 'benchmark_short.json' file and followed the directions it contained for to create the benchmark (feel free to look at this file too).
    3. Coba downloaded 3 data sets from openml.org for use in the benchmark (openml.org can be a little touchy so hopefully you had no problems here).
    4. Coba cached the downloaded data sets from the benchmark in a new .coba_cache folder now contained in the example directory
    5. Coba evaluated 6 Learners on the benchmark and wrote the results of these evaluations to 'benchmark_short.log'

8. How did coba know to do all this? The first item in the list happens automatically, the rest came from code in `bakeoff.py`.

9. Let's look at `bakeoff.py` together to see how the above steps were coded.

      [[images/bakeoff_py.png|width=700px]]

10. We can see on lines 19-26 where the six learners were defined. This is where you could add your own learners.

11. On line 29 we can see where we define which benchmark configuration file to use to create our benchmark. It is also possible to define benchmarks procedurally in code though we recommend using the file format. Benchmark files are easier to save, share and modify than the coding interface.

12. On line 33 we can see exactly where we evaluate our learners. We can also see here were we define the file where the results will be saved.

13. Finally, on line 37 we can see where we told coba to create final summary plot which we already saw.

# In depth analysis

In order to do in-depth analysis we can turn the results of our benchmark execution into three pandas data frames: Learners, Simulations, Rewards.

We can use these dataframes in Jupyter notebook to look at performance for specific data sets or for specific learners. 

We've provided an example notebook of this which looks at the performance of our learners on each of the underlying data sets.

# A longer benchmark

The benchmark we ran above is incredibly short. What if we want to run a more demanding test? We've provided such an example in `benchmark_long.json`. To run this benchmark all you have to do to is edit `line 29` and `line 33` in `bakeoff.py`. Then you can run `bakeoff.py` again. Be warned, this longer benchmark may take a few hours to run. For more information on how to create your own benchmark files see [here](https://github.com/VowpalWabbit/coba/wiki/Custom-Benchmark).

# Configuring Coba

Coba is highly configurable using the `.coba` configuration file. For more on how to leverage this functionality see [here](https://github.com/VowpalWabbit/coba/wiki/Coba-Configuration).