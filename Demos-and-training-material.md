# Additional climate analysis

The demos included in esd include scripts that plot the European temperature reconstruction from [Luterbacher et al (2004)](http://www.ncdc.noaa.gov/paleo/pubs/luterbacher2004/luterbacher2004.html) and run experiment 1 of [CORDEX-ESD](http://wcrp-cordex.ipsl.jussieu.fr/index.php/community/cordex-esd).

## European temperature reconstruction
To plot the European temperature reconstruction:
```r2
demo(EuropeT2mRconstr,ask=FALSE)
```

## CORDEX-ESD Experiment 1
To run the CORDEX experiment: 
```r2
demo(CORDEX.ESD.exp.1.pr,ask=FALSE)
demo(CORDEX.ESD.exp.1.tx,ask=FALSE)
demo(CORDEX.ESD.exp.1.tn,ask=FALSE)
```
# Demonstration videos stored on YoutTube:

* [Part 1: How to work with climate station data](https://youtu.be/FmiUm842ypc)

The R-code used in the part1 demo is as following: 

```r2
## Demonstration of the esd-package: part 1 - working with climate station data
##
## @RasmusBenestad, Oslo, Norway, 2019-01-07

library(esd)
Y <- station(param='precip',src='ghcnd',cntr='Mozambique')
map(Y,FUN='nv',new=FALSE)
diagnose(Y,new=FALSE)
y <- subset(Y,is='BEIRA')
summary(y)
plot(y,new=FALSE)
plot(annual(y,FUN='sum',n.min=200),new=FALSE)
vis(y)

ss <- select.station(src='ghcnd',param='tmax',lon=c(-30,-10),lat=c(-10,10))
map(ss,new=FALSE)
Z <- station(ss)
plot(anomaly(Z),map.show=FALSE,new=FALSE)

X <- retrieve('~/OpenClimateData/data/precip.Asia.nc')
map(X,FUN='max',new=FALSE)
wheel(subset(X,is=1))
diagnose(X,new=FALSE)
```

