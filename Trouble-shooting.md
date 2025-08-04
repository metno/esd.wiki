# Debugging and Troubleshooting in **esd**

When encountering issues with the **esd** package, there are several strategies you can use to debug your code and identify potential problems. This guide provides tips, examples, and solutions for common issues related to the **esd** package.

---

## Debugging with `verbose`

If a function has a `verbose` argument, setting `verbose = TRUE` can provide helpful messages about the process, which may give you clues about the issue. For example:

```r
normal.period <- subset(Oslo, it = c(1961, 1990), verbose = TRUE)
```

**What to check:**
- Look at the messages printed to identify missing attributes, data structure issues, or unexpected behavior.
- If the issue persists, test the function with the provided examples in the manual (e.g., `?subset`) or with the sample data included in **esd**.

---

## Sample Data in **esd**

The **esd** package provides several sample datasets for testing and debugging:
- **Station Data**: `Oslo`, `Ferder`, `bjornholt`, `NACD` (accessed by `station(src = 'nacd')`).
- **Large-Scale Data**: Filtered reanalyses (e.g., `t2m.NCEP`, `?t2m.NCEP`).

**Tip**: If your analysis fails, try repeating it with sample data from **esd** to check whether the problem is related to the structure of your data objects. A mis-specified or missing attribute might be causing the issue.

---

## Debugging with `trace()` and `traceback()`

You can use the following functions to identify where a computation stops:
- `trace()`: Tracks the flow of execution through a function.
- `traceback()`: Displays the sequence of function calls leading to an error.

### Example:
```r
data(Oslo)
trace(PCA(Oslo))  # Add trace to the PCA function
traceback()       # Identify where the error occurs
```

---

## Problem Reading netCDF Data

When encountering issues with reading netCDF files, you can read the data manually as a workaround. Below is an example for retrieving sea surface temperature (SST) data from NOAA:

### Example: Reading netCDF Data
```r
# Open the netCDF file
ncid <- nc_open('/disk1/sst.mnmean.nc')
x <- ncvar_get(ncid, 'sst')
lon <- ncvar_get(ncid, 'lon')
lat <- ncvar_get(ncid, 'lat')
tim <- ncvar_get(ncid, 'time')
nc_close(ncid)

# Read land-sea mask
ncid <- nc_open('/disk1/lsmask.nc')
lsm <- ncvar_get(ncid)
nc_close(ncid)

# Prepare the data
d <- dim(x)
dim(x) <- c(d[1] * d[2], d[3])
x[c(lsm) == 0, ] <- NA  # Mask land points
X <- zoo(t(x), order.by = as.Date(tim + julian(as.Date('1800-1-1'))))

# Convert to esd field object
sst <- as.field(X, lon = lon, lat = lat, param = 'sst', unit = 'deg C',
                longname = 'Sea surface temperature',
                ref = 'Reynolds OI SST',
                src = 'NOAA Optimum Interpolation (OI) SST V2',
                url = 'http://www.esrl.noaa.gov/psd/data/gridded/data.noaa.oisst.v2.html')

# Estimate annual mean SST
SST <- annual(sst)
SST <- subset(SST, it = c(start(SST), 2014))  # Remove incomplete 2015
save(file = '/disk1/SST.rda', SST, sst)
```

---

## Platform-Specific Issues

### Problem: Installing **esd** on Windows
On some Windows platforms, language setup differences may cause issues when installing **esd**. For example:
```plaintext
C:\Program gjenkjennes ikke som en intern eller ekstern kommando,
kj›rbart program eller satsvis fil.
Error: Command failed (1)
```

**Solution**:
1. Install R directly under `C:/` instead of `C:/Program Files/`.
2. Alternatively, create a symbolic link called `Program Files` on `C:/` that points to the correct directory holding the R folder.

---

## Crash While Reading netCDF Files

### Problem:
```plaintext
*** caught segfault ***
address 0x58, cause 'memory not mapped
Happens when reading netCDF files (retrieve). Check ifd you have the latest version of ncdf. Also try ncdf4.

## Writing and checking log files  
In order to investigate if the calculations are correct and check all the details that are outputted in the R environment, one could use the function `sink` which drives the R output into an external connection such as `outputR.txt` then it becomes much easier to follow and double check all the R outputs.  
```r2
# As an example, to check all the CMIP6 files that are available from ESGF, one can use the function `meta.ESGF`. 
# To save all the outputs into a file, one can do the following
# Create and open the connection as
sink("outputR.txt")
# Set verbose = TRUE, to display details of the calculations
meta.test <- meta.ESGF(verbose = TRUE)
# Close the connection as
sink() 
```