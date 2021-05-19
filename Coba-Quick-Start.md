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

[[images/first_plot.png]]
6. This is just the tip of the iceberg. Feel free to close that plot, all the results have been saved. Further down we'll talk about more advanced analysis, but before we do that we'd like to take a brief moment to talk about everything that just happened when you ran the bakeoff script.

# What just happened?

7. When you ran the bakeoff script several things happened all at once:
    * First, coba opened up 'benchmark_short.json' a configuration file that contains all the directions coba needs to reproduce the benchmark.
    * Second, coba downloaded 3 data sets from openml.org for use in the benchmark (openml.org can be a little touchy so hopefully you had no problems here).
    * 

# In depth analysis

Coba itself has almost no dependencies out of the box. However, to use some of the basic contextual bandit learners we provide, and do analysis on the results, there are a number of packages that are nice to have. To run the code in this example you'll need Python 3.6+, Matplotlib, Pandas, VowpalWabbit and Jupyter Notebook. We've provided a Conda requirement file that will create a Conda environment for you with all these packages.

3. To run the code in the example project you'll need to have the follow

If you've already cloned the repo to your local machine you should have the example code already. If you haven't cloned the repo we suggest that you either do that now or download the example directory directly from . 

# A longer benchmark