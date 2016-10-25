### Visualizing LDSC correlations

One good way to visualize the correlations from LDSC is to use a the [corrplot](https://cran.r-project.org/web/packages/corrplot/corrplot.pdf) package, which we used in the [Atlas](http://biorxiv.org/content/early/2015/01/27/014498) and [Brainstorm](http://biorxiv.org/content/early/2016/04/16/048991) papers. 

A working implementation of the code used for the papers can be found [here](https://personal.broadinstitute.org/rwalters/ldsc_misc/plotLDSCcorr.R). 

Usage:
    `Rscript plot_ldsc_corrplot.R CORR_VALUE_FILE P_VALUE_FILE NUM_TESTS`

where `CORR_VALUE_FILE` looks like:

| Trait1 | Trait2 | Trait3
| ------ | ------ | ------ |
| 1 | 0.1 | 0.3
| 0.1 | 1 | 0.5
| 0.3 | 0.5 | 1

and the p-value file looks like:

|   |   |  |  
| ---- | ---- | ---- |
| 1 | 0.1 | 0.05
| 0.1 | 1 | 0.5
| 0.05 | 0.5 | 1

The input files need to be symmetrical (minus the header in correlation file used for phenotype names). If `NUM_TESTS` is zero, Bonferroni correction for multiple testing is done based on all tests in the input file; otherwise, e.g. if plotting a non-symmetrical matrix, enter number of tests. 