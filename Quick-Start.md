To help new users get started quickly we've provided an [example project](https://github.com/VowpalWabbit/coba/tree/master/examples) in our repo. 

It might seem like a lot at first but we'll walk you through each piece of it and promise it isn't as scary as it looks at first.

# Running your first benchmark

1. To start we assume you have your own local copy of the example directory. You can download the directory [here](https://downgit.github.io/#/home?url=https://github.com/VowpalWabbit/coba/tree/master/examples).

2. Once you have a local copy of the example directory open up your preferred command line tool and navigate to the directory.

      [[images/navigate.png|width=300px]]

3. Next we need to make sure you have all the dependencies required for this example. We've provided a conda environment file that will install these dependencies via `conda env create -f environment.yml`. Once you've created the environment run `conda activate coba_example` to activate it.

      [[images/conda_create.png|width=550px]]

4. Now you're ready to run the example benchmark. Type python '.\scripts\First Script.py' into your command line and watch the magic.

      [[images/first_benchmark.png|width=550px]]

5. Once the benchmark finishes running you should see the following simple matplotlib plot summarizing the results.

      [[images/first_plot.png|width=700px]]

6. This is just the tip of the iceberg. Once you're done looking at the plot feel free to close it. All the important data has already been saved. Further down we'll talk about more advanced analysis, but before we do that we'd like to take a brief moment to talk about everything that just happened when you ran the bakeoff script.

# What just happened?

Go ahead and open up '.\scripts\First Script.py'. We've worked hard to keep Coba syntax and class names simple and readable. If that wasn't enough we've added documentation to each line of this script describing what each line does. You can use this script as a template to build from when you're ready to run your own experiments in coba.

# Going Deeper

If you'd like to learn more we've provided several jupyter notebooks walking through code examples to demonstrate how to use Coba to its maximum potential. We have even provided a hosted environment on mybinder where you can play with these notebooks in your browser ([here](https://mybinder.org/v2/gh/VowpalWabbit/Coba/HEAD?filepath=examples/notebooks)).