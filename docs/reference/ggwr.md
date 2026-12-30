# Generalised geographically weighted regression

The function implements generalised geographically weighted regression
approach to exploring spatial non-stationarity for given global
bandwidth and chosen weighting scheme.

## Usage

``` r
ggwr(formula, data = list(), coords, bandwidth, gweight = gwr.Gauss,
 adapt = NULL, fit.points, family = gaussian, longlat = NULL, type = 
c("working", "deviance", "pearson", "response"))
```

## Arguments

- formula:

  regression model formula as in `glm`

- data:

  model data frame as in `glm`, or may be a SpatialPointsDataFrame or
  SpatialPolygonsDataFrame object as defined in package sp

- coords:

  matrix of coordinates of points representing the spatial positions of
  the observations

- bandwidth:

  bandwidth used in the weighting function, possibly calculated by
  `ggwr.sel`

- gweight:

  geographical weighting function, at present
  [`gwr.Gauss()`](https://rsbivand.github.io/spgwr/reference/gwr.gauss.md)
  default, or
  [`gwr.gauss()`](https://rsbivand.github.io/spgwr/reference/gwr.gauss.md),
  the previous default or
  [`gwr.bisquare()`](https://rsbivand.github.io/spgwr/reference/gwr.bisquare.md)

- adapt:

  either NULL (default) or a proportion between 0 and 1 of observations
  to include in weighting scheme (k-nearest neighbours)

- fit.points:

  an object containing the coordinates of fit points; often an object
  from package sp; if missing, the coordinates given through the data
  argument object, or the coords argument are used

- family:

  a description of the error distribution and link function to be used
  in the model, see `glm`

- longlat:

  TRUE if point coordinates are longitude-latitude decimal degrees, in
  which case distances are measured in kilometers; if x is a
  SpatialPoints object, the value is taken from the object itself

- type:

  the type of residuals which should be returned. The alternatives are:
  "working" (default), "pearson", "deviance" and "response"

## Value

A list of class “gwr”:

- SDF:

  a SpatialPointsDataFrame (may be gridded) or SpatialPolygonsDataFrame
  object (see package "sp") with fit.points, weights, GWR coefficient
  estimates, dispersion if a "quasi"-family is used, and the residuals
  of type "type" in its "data" slot.

- lhat:

  Leung et al. L matrix, here set to NA

- lm:

  GLM global regression on the same model formula.

- bandwidth:

  the bandwidth used.

- this.call:

  the function call used.

## References

Fotheringham, A.S., Brunsdon, C., and Charlton, M.E., 2002,
Geographically Weighted Regression, Chichester: Wiley;
<http://gwr.nuim.ie/>

## Author

Roger Bivand <Roger.Bivand@nhh.no>

## Note

The use of GWR on GLM is only at the initial proof of concept stage,
nothing should be treated as an accepted method at this stage.

## See also

[`ggwr.sel`](https://rsbivand.github.io/spgwr/reference/ggwr.sel.md),
[`gwr`](https://rsbivand.github.io/spgwr/reference/gwr.md)

## Examples

``` r
if (require(sf)) {
xx <- as(st_read(system.file("shapes/sids.gpkg", package="spData")[1]), "Spatial")
bw <- 144.4813
# \dontrun{
bw <- ggwr.sel(SID74 ~ I(NWBIR74/BIR74) + offset(log(BIR74)), data=xx,
  family=poisson(), longlat=TRUE)
# }
nc <- ggwr(SID74 ~ I(NWBIR74/BIR74) + offset(log(BIR74)), data=xx,
  family=poisson(), longlat=TRUE, bandwidth=bw)
nc
# \dontrun{
nc <- ggwr(SID74 ~ I(NWBIR74/10000) + offset(log(BIR74)), data=xx,
  family=poisson(), longlat=TRUE, bandwidth=bw)
nc
nc <- ggwr(SID74 ~ I(NWBIR74/10000) + offset(log(BIR74)), data=xx,
  family=quasipoisson(), longlat=TRUE, bandwidth=bw)
nc
# }
}
#> Loading required package: sf
#> Linking to GEOS 3.15.1, GDAL 3.14.0beta2, PROJ 9.9.1; sf_use_s2() is TRUE
#> Reading layer `sids' from data source 
#>   `/home/rsb/lib/r_libs/spData/shapes/sids.gpkg' using driver `GPKG'
#> Simple feature collection with 100 features and 22 fields
#> Geometry type: MULTIPOLYGON
#> Dimension:     XY
#> Bounding box:  xmin: -84.32385 ymin: 33.88199 xmax: -75.45698 ymax: 36.58965
#> Geodetic CRS:  NAD27
#> Bandwidth: 302.9456 CV score: 1204.711 
#> Bandwidth: 489.6869 CV score: 1211.156 
#> Bandwidth: 187.5331 CV score: 1188.477 
#> Bandwidth: 116.2043 CV score: 1197.936 
#> Bandwidth: 197.1794 CV score: 1190.679 
#> Bandwidth: 166.747 CV score: 1183.541 
#> Bandwidth: 147.4414 CV score: 1180.42 
#> Bandwidth: 135.5099 CV score: 1181.441 
#> Bandwidth: 146.8813 CV score: 1180.393 
#> Bandwidth: 145.1043 CV score: 1180.346 
#> Bandwidth: 141.4396 CV score: 1180.461 
#> Bandwidth: 144.5526 CV score: 1180.344 
#> Bandwidth: 144.647 CV score: 1180.343 
#> Bandwidth: 144.6561 CV score: 1180.343 
#> Bandwidth: 144.6555 CV score: 1180.343 
#> Bandwidth: 144.6555 CV score: 1180.343 
#> Bandwidth: 144.6554 CV score: 1180.343 
#> Bandwidth: 144.6555 CV score: 1180.343 
#> Call:
#> ggwr(formula = SID74 ~ I(NWBIR74/10000) + offset(log(BIR74)), 
#>     data = xx, bandwidth = bw, family = quasipoisson(), longlat = TRUE)
#> Kernel function: gwr.Gauss 
#> Fixed bandwidth: 144.6555 
#> Summary of GWR coefficient estimates at data points:
#>                      Min.  1st Qu.   Median  3rd Qu.     Max.  Global
#> X.Intercept.     -6.48492 -6.41926 -6.17762 -5.99460 -5.91504 -6.2007
#> I.NWBIR74.10000. -0.52684 -0.34116 -0.11166  0.19107  0.26542 -0.0126
```
