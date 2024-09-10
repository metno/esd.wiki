Welcome to the esd wiki!

The **esd** R package or library is made freely available by the Norwegian Meteorological Institute ([MET Norway](http:\met.no)) and is for use by the climate community (see [documentation](http://t.co/5D9aWFRJrc) and 
 ['Heavy MET talk' on YouTube](https://www.youtube.com/watch?v=ukInbkU0Ncs)). It was primarily built for statistical [downscaling](http://climatescience.oxfordre.com/view/10.1093/acrefore/9780190228620.001.0001/acrefore-9780190228620-e-27) of climate variables and parameters form global climate models (e.g. ENSEMBLEs, CMIP3/5/6 model results), and has recently been extended to deal with data I/O (e.g. global climate datasets), statistical analysis, and visualization. It also incorporates various aspects of machine learning (ML) techniques, and we hope it will provide a toolbox that is a step towards a solution to the problem described in [the opinion piece by Greene and Thirumalai (2019)](https://eos.org/opinions/its-time-to-shift-emphasis-away-from-code-sharing?utm_source=eos&utm_medium=email&utm_campaign=EosBuzz022219).

Once the **esd** R package is installed, you can get access to a compendium on empirical-statistical downscaling and the manual cited above (R will download a PDF-document) 

```r2
ABC4ESD()
manual()
```

If you use **esd** and want to register, please use [our form](https://docs.google.com/forms/d/1YkS6m0Lod5xoPVoULYG_t9fBn1h7wqsIo-K1IfpCRU4/edit). If we know that there are many who use it, then it  will give us stronger justification to spend our effort on further developement. We also have a [Facebook page](https://www.facebook.com/Rclimateanalysis) where we announce changes etc, and there is also information about the package on [https://sites.google.com/met.no/r-esd](https://sites.google.com/met.no/r-esd).

Please cite the esd package as following: _Benestad et al.. (2015). esd V1.0. Zenodo. 10.5281/zenodo.29385 (http://dx.doi.org/10.5281/zenodo.29385)_. You can also view the contents of these reports on [http://metno.github.io/esd/](http://metno.github.io/esd/).

The **esd-package** is a new generation of analysis and downscaling tool that originated from **clim.pact**, and the [compendium](http://rcg.gvc.gu.se/edu/esd.pdf) on downscaling still applies to **esd** in general, but the examples are old and specific to **clim.pact**. Its principles are similar to those of [Tidyverse](https://r4ds.hadley.nz/intro).

It consists in i) retrieving and manipulating large samples of climate and model data from various sources, ii) computing Empirical Orthogonal Functions (EOFs), Principal Component Analysis (PCA), and Multi-Variate Regressions (MVRs) using very simple R commands and procedures (See Examples).

The **esd** library has been built with the emphasis of traceability, compatibility, and transparency of the data, methods, procedures, and results. 

As the library has been built on R system, it inherits from the large number of R built-in functions and procedures.

>* [How to install the package and load the library?](https://github.com/metno/esd/wiki/0.-How-to-install%3F)
* [Some recommendations before starting using the library.](https://github.com/metno/esd/wiki/1.-Before-Starting)

The **esd** library can be easily tailored to various downscaling projects with few adaptations such as the few examples shown here. Further examples are presented as [Rmarkdown](https://github.com/metno/esd_Rmarkdown) files and [Rshiny apps](https://github.com/metno/esd_Rshiny) also available on github.com.

The main functionalities of the `esd` are 

### Data handling 
  * Formatted datasets (`data(package='esd')`)
  * Select weather station from meta data (stationmeta) based on a list of selection criteria (`select.station()`)
  * Retrieving data from observational weather stations included in the package (`station()`)
  * Retrieving field data from a netcdf file (`retrieve()`)
  * Regridding (`regrid()`)
  * Subsetting (`subset()`)
  * Aggregating - Spatial and temporal aggregation (`aggregate()`)

### Data processing
  * Empirical Orthogonal Functions for fields' objects (`EOF()`)
  * Principal component Analysis for stations' objects (`PCA()`) 

### Downscaling
  * Downscale an ensemble of stations (`DS()`)
  * Downscale an ensemble of stations from an ensemble of gcms (`DSE()`).

### Visualizations
  * Plots for esd objects (`plot()`)
  * Maps for esd objects (`map()`)

### Presentations
  * [The esd R package](https://docs.google.com/presentation/d/1i0AveryP0c_rNN9O-thR8JDm6RYaFl77BL5lh3PEzQI/edit?usp=sharing)
  * [The R-package ‘esd’](https://docs.google.com/presentation/d/1E7V3wj9dlOmsjaPiAzhplSw4pYsfu6DLfx7UtedaQuE/edit?usp=sharing)

