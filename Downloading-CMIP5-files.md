You can try this script to make the process of downloading many files in connection with large CMIP5 ensemble more efficeient. 

```r2
# Description / download.cmip5 !

# This script allows downloading CMIP3 and CMIP5 climate variables automatically from the climate explorer KNMI Web link "http://climexp.knmi.nl"

## Created by 	     	abdlekader.mezghani@met.no 
## Created  		2012-09-18
## Updated by		kajsa.parding@met.no
## last updates	        2016-09-26 


## The cmip3.download function works only for sresa1b 
cmip3.download <- function(experiment=c('sresa1b'),varid=c('tas','pr','psl'),
                          url="http://climexp.knmi.nl/IPCCData", path="~/",
                          off=FALSE,force=FALSE) {
  

  for (iexp in experiment) {
    for (ivar in varid) {
      ## Loop on the number of experiments
      for (irun in 0:110) {
        ## Update experiment number
        if (irun < 10) run.id = paste("0",as.character(irun),sep="") else run.id = paste("",as.character(irun),sep="")
        
        ## Create output directory for the climate experiment
        path.exp <- file.path(path[grep(iexp,experiment)],paste('20c3m',experiment,sep='-'),fsep = .Platform$file.sep)
        if (!file.exists(path.exp)) dir.create(path.exp)
        print(path.exp[grep(iexp,experiment)])
        ## Define the output file
        destfile <- paste(path.exp,varid[grep(ivar,varid)],sep="/") 
        destfile <- paste(destfile,"_cmip3",sep="")
        destfile <- paste(destfile,run.id,sep="_")
        destfile <- paste(destfile,"_144.nc",sep="")
       
        if (!file.exists(destfile) | force) {
          ## Update output filename with attributes:
          urlfile  <- paste(url,iexp,sep="/")      # add var directory
          urlfile  <- paste(urlfile,ivar,sep="/") # add v.name
          urlfile  <- paste(urlfile,"_cmip3",sep="") 	# add text
          urlfile  <- paste(urlfile,run.id,sep="_") 		# add exp ID number
          urlfile  <- paste(urlfile,"_144.nc",sep="") 		# add file ext
                                  
          ## Update Outdir
          ## outdir_upd <- paste(paste(paste(outdir,exp.names[exp.c],sep=""),v.names[climvar],sep="."),"/",sep="")
          ## setwd(outdir_upd)
          
          download.file(url = urlfile, destfile, method = "auto", quiet = FALSE, mode = "w",cacheOK = TRUE)
          if (file.info(destfile)$size < 1000) file.remove(destfile)                         
        }
      }
    }# End for
    
  }
}

cmip5.download <- function(experiment=c('rcp26','rcp45','rcp60','rcp85'),varid=c('tas','pr','psl'),
                           url="http://climexp.knmi.nl/CMIP5/monthly/", 
			   path="~/",off=FALSE,force=FALSE,verbose=FALSE) {
  
  if(verbose) print("cmip5.download")
  for (iexp in experiment) {
    if(verbose) print(iexp)
    for (ivar in varid) {
      if(verbose) print(ivar)
      ## Loop on the number of experiments
      for (irun in 0:110) { ## 
        if(verbose) print(irun)
        ## Update experiment number
        if (irun < 10) run.id = paste("00",as.character(irun),sep="")
        else if (irun < 100) run.id = paste("0",as.character(irun),sep="")
        else run.id <- as.character(irun)
        
        ## Create output directory for the climate experiment
        path.exp <- file.path(path[grep(iexp,experiment)],experiment,fsep = .Platform$file.sep)
        if (!file.exists(path.exp)) dir.create(path.exp)
        print(path.exp[grep(iexp,experiment)])
        ## Define the output file
        destfile <- paste(path.exp,varid[grep(ivar,varid)],sep="/") 
        destfile <- paste(destfile,"_Amon_ens_",sep="")
        destfile <- paste(destfile,iexp,sep="")
        destfile <- paste(destfile,run.id,sep="_")
        destfile <- paste(destfile,".nc",sep="")
        
        if (!file.exists(destfile) | force) {
          ## Update output filename with attributes:
          urlfile  <- paste(url,ivar,sep="")      # add var directory
          urlfile  <- paste(urlfile,ivar,sep="/") # add v.name
          urlfile  <- paste(urlfile,"_Amon_ens_",sep="") 	# add text
          urlfile  <- paste(urlfile,iexp,sep="") 	# add exp.name
          urlfile  <- paste(urlfile,run.id,sep="_") 		# add exp ID number
          urlfile  <- paste(urlfile,".nc",sep="") 		# add file ext
          
          ## Update Outdir
          ## outdir_upd <- paste(paste(paste(outdir,exp.names[exp.c],sep=""),v.names[climvar],sep="."),"/",sep="")
          ## setwd(outdir_upd)
          
          download.file(url = urlfile, destfile, method = "auto", quiet = FALSE, mode = "w",cacheOK = TRUE)
          ##if (file.info(destfile)$size < 1000) file.remove(destfile)                         
        }
      }
    }# End for
    
  }
}
```