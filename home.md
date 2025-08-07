# Welcome to the **esd** Wiki!

The **esd** R package (or library) is freely provided by the Norwegian Meteorological Institute ([MET Norway](http://met.no)) for use within the climate community. See the [documentation](http://t.co/5D9aWFRJrc) and the [*Heavy MET Talk* on YouTube](https://www.youtube.com/watch?v=ukInbkU0Ncs) for more information. In case you do not want to download the document, you can also navigate the documentation from [here](https://metno.github.io/esd).

The package was primarily designed for statistical [downscaling](http://climatescience.oxfordre.com/view/10.1093/acrefore/9780190228620.001.0001/acrefore-9780190228620-e-27) of climate variables and parameters derived from global climate models (e.g., ENSEMBLEs, CMIP3/5/6 model results). It has since been extended to handle data I/O (e.g., global climate datasets), statistical analysis, and visualization. Additionally, it incorporates aspects of machine learning (ML) techniques, offering a toolbox aimed at addressing challenges like those described in [Greene and Thirumalai (2019)](https://eos.org/opinions/its-time-to-shift-emphasis-away-from-code-sharing?utm_source=eos&utm_medium=email&utm_campaign=EosBuzz022219):

  - Sharing code is insufficient due to poor documentation, dependency issues, and limited data accessibility, which hinder **reproducibility**: .
  - No strong incentives to prioritize **transparency**, documentation, or adherence to coding best practices, leading to inconsistent workflows.
  - Lack of formal training in software development, and **insufficient collaboration** with software experts exacerbates technical debt and usability issues.

The esd package addresses some of these challenges by providing tools that integrate metadata with climate data, ensuring traceability and transparency.
    
By adhering to the FAIR principles (Findable, Accessible, Interoperable, and Reusable), esd promotes reproducibility and accessibility in climate data analysis.

# Getting Started

Once the **esd** R package is installed, you can access a compendium on empirical-statistical downscaling, along with the manual mentioned above. To download the PDF documentation, use the following commands in R:

```r
ABC4ESD()
manual()
```

If you use **esd**, we encourage you to register using [this form](https://docs.google.com/forms/d/1YkS6m0Lod5xoPVoULYG_t9fBn1h7wqsIo-K1IfpCRU4/edit). Knowing how many people use the package helps justify further development. We also have a [Facebook page](https://www.facebook.com/Rclimateanalysis) where we announce updates and share information. Additional details about the package are available at [this site](https://sites.google.com/met.no/r-esd).

---

## Citation

If you use the **esd** package, please cite it as follows:  
_Benestad et al. (2015). esd V1.0. Zenodo. [10.5281/zenodo.29385](http://dx.doi.org/10.5281/zenodo.29385)._  

The contents of related reports can also be viewed at [http://metno.github.io/esd/](http://metno.github.io/esd/).

---

## About the Package

The **esd** package is a next-generation tool for analysis and downscaling, originating from **clim.pact**. While the [compendium](http://rcg.gvc.gu.se/edu/esd.pdf) on downscaling still applies to **esd**, the examples are somewhat outdated and specific to **clim.pact**. The package's principles align with those of [Tidyverse](https://r4ds.hadley.nz/intro).

### Key Features

1. **Data Handling**:  
   - Retrieve and manipulate large climate/model datasets from various sources.  
   - Compute Empirical Orthogonal Functions (EOFs), Principal Component Analysis (PCA), and Multi-Variate Regressions (MVRs) using simple R commands and procedures.  

2. **Emphasis on Quality**:
   - Built with traceability, compatibility, and transparency in mind for data, methods, procedures, and results.

3. **Leverages R**:
   - Inherits functionality from R's extensive built-in functions and procedures.

---

## Recommendations and Installation

>* [Recommendations before starting.](https://github.com/metno/esd/wiki/0.-ReadMe)
>* [How to install the package and load the library?](https://github.com/metno/esd/wiki/1.-How-to-install%3F)  

---

## Main Functionalities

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

---

## Presentations

  * [The esd R package](https://docs.google.com/presentation/d/1i0AveryP0c_rNN9O-thR8JDm6RYaFl77BL5lh3PEzQI/edit?usp=sharing)
  * [The R-package ‘esd’](https://docs.google.com/presentation/d/1E7V3wj9dlOmsjaPiAzhplSw4pYsfu6DLfx7UtedaQuE/edit?usp=sharing)