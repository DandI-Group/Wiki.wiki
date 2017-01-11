Software for Bayesian data assimilation and Bayesian inverse problems

# Useful python environment manager
Continuum [Anaconda](https://www.continuum.io/downloads) is a great resource to manage your python environment.
It has prebuilt binaries so you can easily install things like numpy and scipy without having to track down libraries like ATLAS, BLAS, or LAPACK.
Most of the packages below can be installed via ``conda install [package]`` e.g. ``conda install numpy``.
To see everything conda is capable of checkout out http://conda.pydata.org/docs/using/index.html.


# Useful python packages
## General
* [numpy](http://docs.scipy.org/doc/numpy/reference/): most of the standard arrays etc you're used to with matlab 
* [scipy](http://docs.scipy.org/doc/scipy/reference/): some extra, useful functions like more linear algebra, optimization, curve fitting etc.
* [pandas](http://pandas.pydata.org/pandas-docs/version/0.18.1/): really useful for labeling numpy arrays especially when handling time-series data
* [matplotlib](http://matplotlib.org/): the defacto python plotting library
* [seaborn](http://stanford.edu/~mwaskom/software/seaborn/): makes matplotlib plots pretty and add some statistical plotting types
* [scikits](https://scikits.appspot.com/scikits): Here are a number of different packages that integrate with numpy/scipy and provide some special functionality like scikit-cuda for working with GPU arrays and scikit-learn for machine learning

## Speeding up python
* [numba](http://numba.pydata.org/): easy to use JIT compiler with python syntax
* [cython](http://cython.org/): write C extensions and call them from python
* [f2py](http://docs.scipy.org/doc/numpy-dev/f2py/): call fortran from python
* [mpi4py](http://mpi4py.readthedocs.io/en/stable/): MPI bindings for python
* [pycuda](https://mathema.tician.de/software/pycuda/): use numpy arrays on a GPU for a huge speed increase

## Machine Learning
* [scikit-learn](http://scikit-learn.org/stable/)
* [theano](http://deeplearning.net/software/theano/introduction.html#introduction)

## Stats
* [statsmodels](http://www.statsmodels.org/stable/index.html): lots of statistical functionality

## Monte Carlo
* emcee: the MCMC hammer: affine invariant importance sampler  - [python package](http://dan.iel.fm/emcee/current/)

## Solvers
* [fenic](https://fenicsproject.org/documentation/): finite element differential equation solver

## Reproducible research
* [sumatra](http://sumatra.readthedocs.io/en/0.7.4/): python package that keeps track of simulation code, runs and results. It can be used from the command line so your code does not need to be python.

# Useful Matlab packages
* emcee: the MCMC hammer: affine invariant importance sampler  -  [matlab package](https://www.mathworks.com/matlabcentral/fileexchange/49820-ensemble-mcmc-sampler)

## Latex templates
* Andrew
