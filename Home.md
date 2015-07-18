Documentation
====

Overview
----

Suppose you have a program that takes some arguments as inputs, and produces some result such as an SVM implementation which takes the regularization parameter C and outputs cross validation accuracy. You often want to try a lot of different argument configurations and do some analysis. It is bad to do it manually because

 * It is annoying to write scripts again and again for many slightly different tasks
 * It is *inefficient*: simple scripts cannot utilize the power of many worker nodes and cores
 * Sometimes you want to perform very simple analysis such as computing the mean and standard deviation across all runs for each argument configuration but it is very annoying to do this

Experiments is a tool to do such experiments *automatically*, and it can

 * Do the experiments in parallel on multiple machines
 * Help analyze data via a Map-Reduce based analysis module

To use experiments, you need

 * A shared file system across all nodes (such as NFS), for multi-machine parallelism
 * (Optional) [matplotlib](http://matplotlib.org/) and [NumPy](http://matplotlib.org/), for plotting and analyzing data

To do an experiment, you only need to

 * Write a configuration file
 * Edit your program according to the Experiments output format
 * Write some simple python scripts to analyse data and create plots

Getting Started
----

### Installation

Just `git clone https://github.com/cjf00000/experiments.git` and put the experiments folder in a shared storage. I put it in `/home/lijm/jianfei/experiments`, where my `/home` is a globally shared NFS.

### Task

As an example, let's try the experiments toolbox with a program which generates some Gaussian random numbers for a given sample size. Let's assume that our task is to get different sample sizes, for each sample size run the program multiple times, and report the mean and standard deviation for the mean and variance at each sample size. 

    import random, sys, time

    n = int(sys.argv[1])

    for i in xrange(n):
        print 'id %d value %f' % (i, random.normalvariate(0, 1))

    time.sleep(5)

The program takes one argument: the number of samples, generate some samples and then sleep 5 seconds to simulate a more realistic (slow) workload. It will generate output in this format

    id 0 value -0.263906
    id 1 value -0.915202
    id 2 value -0.705837
    id 3 value -0.079810
    id 4 value 0.526645
    id 5 value -0.417105
    id 6 value -0.302412
    id 7 value -0.132415
    id 8 value -0.078161
    id 9 value -0.760421

, which Experiments will collect. Generally, the output format is

    <variable 1> <value> <variable 2> <value> ... <variable n> <value> <field name> <value>

Each result entry is a \<key, value\> pair, where 

    key: argument 1:value, ..., argument n: value, variable 1: value, ..., variable n: value, name: field name
    value: a real number

The reason we have variables is that the program may generate a series of results, such as n random numbers, or training accuracy per each iteration, etc. 

By default, Experiments collects output from stdout. You may also let Experiments collect output from a file, by accepting an additional argument for output file path, and slightly changing the configuration file. See `examples/gaussian-fileout` for an example.

###Configuration

The configuration file is of the format:

    {
        "name": "gaussian",

        "variables":
            [ ["n", [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]],
              ["run", [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]] ],

        "command": ["python", "/home/lijm/jianfei/experiments/examples/gaussian/gaussian.py", "$n"]
    }

This is basically a json file, where:  

 * name: name of experiments
 * variables: free arguments and their range
 * command: command to run the program, Experiments will substitute $variables with the actual value in the experiments

Note that the absolute path is needed for the program and input data.

### Running the experiment

At this moment your directory tree should look like this

        ├── analyse-gaussian.py             # Experiments source code
        ├── analyse.py
        ├── analyse-svm.py
        ├── dir.py
        ├── examples                        # Examples
        │   ├── gaussian
        │   │   ├── config.json             # Configuration file
        │   │   └── gaussian.py             # Program to experiment with
        │   └── liblinear
        │       ├── config.json
        │       └── wrapper.sh
        ├── experiment-server               # Experiments source code continued 
        ├── experiment-worker
        ├── result.py
        └── utils.py

First we start the Experiments server

    ./experiment-server examples/gaussian/config.json

You will see a progress bar as well as the estimated time remaining. 

Then start the Experiments worker: we have one 12 core machine, so we use a for-loop to spawn 12 workers. If you have multiple machines, do this on every machine so that you can spawn 12 workers per machine.

    for ((i=0; i<12; i++)); do ./experiment-worker examples/gaussian/config.json & done

Now you can monitor the progress of the experiments. Both the server and worker can be paused and the progress resumes automatically when you run server/worker again. 

    gaussian: 100/100 (100%) Time: 00:01:02

62 seconds are used. Since we are running 100 experiments with 5 seconds each, the speedup is 500/62 = 8 using 12 cores.

You can see a `gaussian` folder that is generated in your current directory, which contains the experimental results. If you want rerun the experiment simply delete this folder.

Analyze the results
----

Experiments provides a simply python interface to explore the data. 

To continue this tutorial you need `matplotlib` and `NumPy`: 

    pip install matplotlib numpy

Generally Experiments provides result analysis functionality via a Result object, to get the result

        import sys
        import analyse
        import math
        import numpy           # For mean and var
        from pylab import *    # For creating plots

        config_file_name = sys.argv[1]
        result = analyse.get_result(config_file_name)

result is a dictionary of \<key, value\> pairs as we stated in the Task section. The dictionary can be accessed by result.data

    >>> result.data
    {(('id', 54.0), (u'n', 80), ('name', 'value'), (u'run', 8)): 0.293597, 
     (('id', 53.0), (u'n', 80), ('name', 'value'), (u'run', 9)): -1.189322,
     ....

Now we group results by `n` and `run`, dropping the `id` and `name` field. This will created a Result object with list of real numbers as the value

        result = result.group_by(["n", "run"])
        >>> result.data
        {((u'n', 60), (u'run', 4)): [1.54258, 1.190551, ..., -0.388457], 
         ((u'n', 100), (u'run', 8)): [0.415608, 0.711393, ..., ]
         ...

To compute the mean and variance within each group, we use the reducev method, which takes a map from list of real numbers to a single real number

        mean = result.reducev(lambda x : numpy.mean(x))
        var = result.reducev(lambda x : numpy.var(x))

        >>> mean.data
        {((u'n', 60), (u'run', 4)): -0.095488666666666694, 
         ((u'n', 100), (u'run', 8)): -0.12685669999999999, 
         ...

Now we want to group by `n` and create lists of different runs, then compute the mean and standard deviation, finally convert the result to a numpy array. We use `items()` method to convert the dictionary to a matrix.

        mean_mean = numpy.array(mean.group_by(["n"]).reducev(lambda x : numpy.mean(x)).items())
        mean_stdev = numpy.array(mean.group_by(["n"]).reducev(lambda x : math.sqrt(numpy.var(x))).items())

        var_mean = numpy.array(var.group_by(["n"]).reducev(lambda x : numpy.mean(x)).items())
        var_stdev = numpy.array(var.group_by(["n"]).reducev(lambda x : math.sqrt(numpy.var(x))).items())

        >>> mean_mean
       array([[  1.00000000e+01,   7.17231000e-02],
       [  2.00000000e+01,   3.74428812e-02],
       [  3.00000000e+01,   5.02110125e-02],
       [  4.00000000e+01,  -7.49226667e-02],
       [  5.00000000e+01,  -3.42237780e-02],
       [  6.00000000e+01,  -1.92221929e-02],
       [  7.00000000e+01,   5.93749841e-03],
       [  8.00000000e+01,  -1.53880275e-02],
       [  9.00000000e+01,  -5.09778478e-02],
       [  1.00000000e+02,   7.54890556e-03]])

Now we can plot the mean and variance

        subplot(2, 1, 1)
        errorbar(mean_mean[:,0], mean_mean[:, 1], mean_stdev[:, 1])
        xlabel('number of samples')
        ylabel('mean')
        xlim([0, 110])

        subplot(2, 1, 2)
        errorbar(var_mean[:,0], var_mean[:, 1], var_stdev[:, 1])
        xlabel('number of samples')
        ylabel('variance')
        xlim([0, 110])

        show()

![](https://github.com/cjf00000/experiments/blob/master/doc/mean-and-var.png)

We can observe

  * mean is close to 0 and variance is close to 1, indicating the random number generator is correct
  * standard deviation of mean goes down as sample size increases, which matches the theoretical results

If you do not like matplotlib and NumPy, you may save the result to a text file and use your favorite software (Excel / Matlab) to draw figures.