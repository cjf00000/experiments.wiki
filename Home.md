Documentation
====

Overview
----

Suppose you have a program which takes some arguments and produce some results, for instance, a SVM program which takes the regularization parameter C and output cross validation accuracy. You often want to try a lot of different argument configurations and do some analysis. It is bad to do it manually because

 * It is annoying to write scripts again and again for many slightly different tasks
 * It is *inefficient*: simple scripts cannot utilize the power of many worker nodes and cores
 * Sometimes you want to perform very simple analysis such as computing the mean and standard deviation across all runs for each argument configuration but it is very annoying to do this

Experiments is a tool to do experiments *automatically*, which can

 * Do the experiments in parallel on multiple machines
 * Help analyze data via a Map-Reduce based analysis module

To use experiments, you need

 * A shared file system across all nodes (such as NFS), for multi-machine parallelism
 * (Optional) [matplotlib](http://matplotlib.org/) and [NumPy](http://matplotlib.org/), for plotting and analyzing data

Getting Started
----

### Task
Assuming you want to do some experiments with a Gaussian random number generator:

    import random, sys, time

    n = int(sys.argv[1])

    for i in xrange(n):
        print 'id %d value %f' % (i, random.normalvariate(0, 1))

    time.sleep(5)

The program takes one argument: the number of samples, generate some samples and then sleep 5 seconds to simulate a more realistic (slow) workload.