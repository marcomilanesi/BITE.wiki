# BITE: BioInformatics Tools for Everyone
## How to run Treemix analyses

### Run Treemix software
BITE provides BASH script to run Treemix in the standard way and bootstrap mode. 
The script could be saved in the working directory run on R the BITE functio `treemix.script`.

Here some information about `Treemix.sh` and `Treemix_bootstrap.sh` BASH script. The way to run them in the terminal is, for example: 
```
sh Treemix.sh arg1 arg2 ...
```


#### Treemix.sh
This BASH script run Treemix in the standard way (i.e. one per migration tested). 

The 10 script arguments (in order) are:

- _infile_: Binary PLINK file without extension
- _numk_: Maximum number of migration you want to model
- _ncore_: Number of cores to use
- _blockk_: Block size
- _outgroup_: Name of the outgroup population. If you want to run Treemix as an unrooted ML tree the value need to be 'NoOutgroup' (without quotes)
- _plink_: PLINK alias 
- _chr_: Number of autosomal chromosomes
- _pathP2T_: Path to "plink2treemix.py" script
- _f3_: f3 stats. Value: TRUE/FALSE.
- _f4_: f4 stats. Value: TRUE/FALSE.
- _outname_: Output name

About the options, please refer to Treemix manual and the related publication. They will help you to select the best parameters for your analysis.
**Only PLINK v1.9 is allowed. **


#### Treemix_bootstrap.sh
This BASH script run Treemix in "bootstrap" mode: only one migration however tested more than once. 

The 8 script arguments (in order) are:

- _infile_: Treemix input file
- _numk_: Maximum number of migration you want to model
- _ncore_: Number of cores to use
- _blockk_: Block size
- _outgroup_: Name of the outgroup population. If you want to run Treemix as an unrooted ML tree the value need to be 'NoOutgroup' (without quotes)
- _nboot_: number of bootstrap replicates
- _pathP_: Path to path to `Phylip consense` program
- _outname_: Output name

**In this case the input file is the Treemix input file format and not PLINK binary file.** 
To create this file you can run `Treemix.sh` or directly `plink2treemix.py` script from Treemix installation. For more information please visit [Treemix blog](https://bitbucket.org/nygcresearch/treemix/wiki/Home). The 03/12/2012 post explain how to use this script and the requires steps before using it. 
**Phylip consense program need to be installed before.**


### How to plot Treemix results

##### Treemix
Please see the help page from `plot_tree` BITE function^ for more details. 

##### Treemix - Residual
Please see the help page from `plot_resid` BITE function^ for more details. 

##### Treemix - Fit
Please see the help page from `treemix.fit` BITE function for more details. 

##### Treemix - Drift
Please see the help page from `treemix.drift` BITE function for more details. 

##### Treemix bootstrap
Please see the help page from `treemix.bootstrap` BITE function for more details. 


^ These functions are R functions provided together with Treemix software (plotting_funcs.R file) (Pickrell and Pritchard, 2012). The autours of BITE package included them as they were. For any doubt about the function, please contact the original authors. (Pickrell, J. K. and Pritchard, J. K. (2012) Inference of Population Splits and Mixtures from Genome-Wide Allele Frequency Data. http://dx.doi.org/10.1371/journal.pgen.1002967.)
