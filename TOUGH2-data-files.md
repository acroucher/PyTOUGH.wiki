## The PyTOUGH `t2data` module

TOUGH2 takes its main input for a simulation from a formatted text file, referred to here as the **TOUGH2 data file**.  This file contains information on the model grid, generators, time stepping and other parameters.

The PyTOUGH `t2data` module enables the user to handle TOUGH2 data files using Python scripts.  You can import it in the usual ways, e.g.:

`from t2data import *`

(**Tip**: note that if you import the `t2data` module, and you also want to use the `mulgrids` module, you don't need to import that separately, because `t2data` imports it itself.)

## The `t2data` class

The main 

## The properties of a `t2data` object

## What can a `t2data` object do?

### Reading and writing

### Running simulations

### Transferring data from another model

### Conversions

[Back to Contents page](https://github.com/acroucher/PyTOUGH/wiki/PyTOUGH-Tutorial)