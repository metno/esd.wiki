# Automating Downscaling for Large Ensembles with Parallel Processing

When working with large ensembles of climate simulations (e.g., CMIP5/CMIP6) across multiple emission scenarios or numerous station time series, parallelizing the downscaling process on a Linux cluster can significantly improve efficiency.

This example focuses on downscaling Nordic temperature data using the esd package for the Norwegian Climate Service. It provides a systematic approach to handle seasonal, parameter-specific tasks across various emission scenarios (e.g., RCP45, RCP85) and includes functionality for:

 - Filling missing data.
 - Performing PCA-based regression.
 - Running ensemble downscaling.

This guide demonstrates how to automate downscaling tasks using a combination of bash scripts, job scripts, and R scripts.

---

## Step 1: Bash Script for Job Submission

The bash script iterates over parameters, seasons, and emission scenarios to generate and submit individual jobs for parallel execution.

### Bash Script:
```bash
#!/bin/bash

echo "Submit downscaling jobs for KSS as parallel tasks"
for PARAM in t2m mu fw
do  
  for SEASON in djf mam jja son 
  do
    for RCP in rcp45 rcp85 rcp26
    do
      echo dse4KSS.$PARAM.$SEASON.$RCP.job
      sed 's|param|'$PARAM'|;
           s|season|'$SEASON'|;
           s|rcp|'$RCP'|' dse4KSS.job > dse4KSS.$PARAM.$SEASON.$RCP.job
      qsub dse4KSS.$PARAM.$SEASON.$RCP.job
    done
  done
done 
```

### Explanation:
1. **Parameters (`PARAM`)**: Variables to downscale (e.g., `t2m` for temperature, `mu` for mean precipitation, `fw` for wet frequency).
2. **Seasons (`SEASON`)**: Seasonal subsets (e.g., `djf`: December-February, `mam`: March-May).
3. **Emission Scenarios (`RCP`)**: Scenarios like `rcp45`, `rcp85`, and `rcp26`.
4. **Job Template**: The script uses `sed` to replace placeholders in a job-script template with specific values for each combination of parameters, seasons, and scenarios, and submits the job using `qsub`.

---

## Step 2: Job Script Template

The job script template defines the parameters for each individual job submitted to the cluster.

### Job Script Template:
```bash
#!/bin/bash -f
#$ -S /bin/bash
#$ -N dse4KSS_param.rcp.season_JOB 
#$ -l h_rt=00:30:00
#$ -q ded-parallel.q
#$ -M <my.email@address>
#$ -m ae
#$ -o <output-path>/dse-t2m4KSS_JOB.$JOB_ID.out
#$ -e <output-path>/dse-t2m4KSS_JOB.$JOB_ID.err

# Load required modules
# module add netcdf R 

# Execute the R script
Rscript <path-to-R-script>/dse4KSS.R 'param' 'rcp' 'season'
```

### Explanation:
1. **Job Name (`#$ -N`)**: Dynamically replaced with the parameter, season, and RCP scenario.
2. **Wall Time (`#$ -l h_rt`)**: Specifies the maximum runtime for the job (e.g., 30 minutes).
3. **Queue (`#$ -q`)**: Specifies the queue for parallel execution.
4. **Email Notification (`#$ -M`)**: Sends notifications for job events (e.g., abort, exit).
5. **Output/Error Logs**: Directs output and error logs to specific files.

---

## Step 3: R Script for Downscaling

### R Script: Downscaling Nordic Temperatures for KSS

This R script performs downscaling for Nordic temperature data using the **esd** package. The script is designed to handle seasonal and parameter-specific downscaling tasks for different emission scenarios (e.g., RCP45, RCP85). It includes functionality for filling missing data, performing PCA-based regression, and running ensemble downscaling.

---

### Overview

### Key Features:
1. **Handles Missing Data**: Uses PCA-based regression to fill missing data.
2. **Flexible Parameters**: Allows user-specified parameters (`t2m`, `mu`, `fw`) and functions (`mean`, `wetmean`, etc.).
3. **Seasonal Downscaling**: Supports seasonal subsets (e.g., DJF, MAM).
4. **Emission Scenarios**: Processes multiple RCP scenarios (e.g., RCP45, RCP85).
5. **Predictor and Predictand**: Retrieves large-scale predictors and station-based predictands.

---

### Script: Downscaling Process

The R script performs the actual downscaling for each job using the **esd** package.

### R Script:
```r2
#!/usr/bin/env Rscript
args=commandArgs(trailingOnly=TRUE)

## R-job for downscaling Nordic temperatures for KSS 
print('--- R-job for downscaling Nordic temperatures for KSS ---')
print(args)

library(esd)

## Function definitions:

downscale <- function(Y,predictor,it='djf',param='t2m',FUN='mean',FUNX='mean',
                      period=c(1950,2015),plot=FALSE,rcp='rcp45',verbose=FALSE,
                      lon=c(-20,40),lat=c(50,80),ip=1:6,n=6,
                      pattern='tas_Amon_ens',
                      rel.cord=FALSE,select=NULL) {
  
  print('downscale')
  
  ## Use a time and space window:  
  Y <- subset(Y,it=period)
  Y <- subset(Y,is=list(lat=lat,lon=lon))
  
  ## Estimate seasonal means & weed out stations with little data
  Y4 <- subset(as.4seasons(Y,FUN=FUN),it=it)
  ok <- apply(coredata(Y4),1,nv)
  Y4 <- subset(Y4,it=ok>0)
  nok <- apply(coredata(Y4),2,nv)
  Y4 <- subset(Y4,is=nok>15)
  
  print(paste(round(100*sum(!is.finite(Y4))/length(!is.finite(Y4))),'% missing',
              sep=''))
  if (plot) map(Y,FUN=FUN,cex=-2)
  
  nmiss <- round(100*sum(!is.finite(Y4))/length(!is.finite(Y4)))
  #print(paste(nmiss,'% missing',sep=''))
  
  ## Fill missing data using PCA-based regression
  Z <- pcafill(Y4)
  
  pca <- PCA(Z,n=n)
  if (plot) plot(pca)
  
  ## Downscale results
  print('DSensemble')
  dse.pca <- DSensemble(pca,predictor=predictor,FUNX=FUNX,verbose=verbose,
                        biascorrect=TRUE,rcp=rcp,ip=ip,select=select,
                        pattern=pattern,
                        lon=lon,lat=lat,rel.cord=rel.cord,it=it,plot=plot)
  
  attr(dse.pca,'N.missing') <- nmiss
  invisible(dse.pca)
}

##-----------------------------------------------------------------------
## Define season and parameter: passed from the parameters

print('Settings')
param <- args[1]  # parameter
rcp <- args[2]
it <- args[3]
if (param=='t2m') {
  reanalysis <- 'air.mon.mean.nc'
  FUN='mean'
  FUNX='mean'
  pattern='tas_Amon_ens'
  predictand <- '<path>/t2m.nordic.rda'
  varid <- 'tg'
}
if (param=='mu') {
  reanalysis <- 'air.mon.mean.nc'
  FUN='wetmean'
  FUNX='C.C.eq'
  pattern='tas_Amon_ens'
  predictand <- '<path>/rr.nordic.rda'
  varid <- 'precip'
}
if (param=='fw') {
  reanalysis <- 'slp.mon.mean.nc'
  FUN='wetfreq'
  FUNX='mean'
  pattern='psl_Amon_ens'
  predictand <- '<path>/rr.nordic.rda'
  varid <- 'precip'
}

outdir <- <to-be-filled-in>
if (!file.exists(outdir)) dir.create(outdir)

lon=c(-30,30); lat=c(50,75)

verbose=FALSE

## Retrieving the data
## Get the predictand data: daily temperature from ECAD:

print('Retrieve data')

if (!file.exists(predictand)) {
  ss <- select.station(param=varid,lon=c(5,30),lat=c(55,72),src='ecad',nmin=50)
  Y <- station(ss)
  save(Y,file=predictand)
} else load(predictand)

## Only use the most recent 66 years 
Y <- subset(Y,it=c(1960,2015))
## Remove records with many missing datapoints
nv <- apply(coredata(Y),2,'nv')
Y <- subset(Y,is=nv > 14000)

print('predictand')

  ## Get the large-scale predictor:
  if (!exists('predictor')) {
    T2M <- retrieve(reanalysis,lon=lon,lat=lat)
    predictor <- subset(as.4seasons(T2M,FUNX=FUNX),it=it)
  } else if (length(month(subset(predictor,it=it)))==0)
    predictor <- subset(as.4seasons(T2M,FUNX=FUNX),it=it) 
  
  print(paste('Generating dse.kss.',param,'.',rcp,'.',it,'.rda',sep=''))
  
  ## Carry out the downscaling:
  if (!file.exists(paste('dse.kss.t2m.',rcp,',.',it,'.rda',sep=''))) {
    Z <- downscale(Y,predictor,it,param,rcp='rcp26',FUN=FUN,FUNX=FUNX,
                   lon=lon,lat=lat,verbose=verbose)
    save(file=paste(outdir,'dse.kss.',param,'.',rcp,'.',it,'.rda',sep=''),Z)
  }
  
 
print('--- Completed downscaling ---')
```
