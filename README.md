# wgomMaxent-repository

This repository contains data associated with a research paper entitled  
"Challenges and limitations in incorporating existing occurrence datasets to high resolution species distribution models of Gulf of Maine macroalgae"

**Software, packages, and utilities**  
The following software was used in the course of this research:
- [Google Earth Engine](https://earthengine.google.com/), JavaScript web interface
- [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview), version 2.9.0
- [R](https://www.r-project.org/), version 4.3.0
- [Maxent](https://biodiversityinformatics.amnh.org/open_source/maxent/), version 3.4.3

The following R packages were used in the course of this research:
- [corrplot](https://cran.r-project.org/web/packages/corrplot/index.html) (used to visualize data collinearity)
- [dplyr](https://cran.r-project.org/web/packages/dplyr/index.html) (used to sort, filter, and group data)
- [ggplot2](https://cran.r-project.org/web/packages/ggplot2/index.html) (used to visualize data)
- [scales](https://cran.r-project.org/web/packages/scales/index.html) (used to rescale data)
- [terra](https://cran.r-project.org/web/packages/terra/index.html) (used to manipulate raster data)

The following ArcGIS Pro utility was used in the course of this research:
- [Arc Hydro](https://www.esri.com/en-us/industries/water-resources/arc-hydro), version 2.9.111

**Datasets**  
The following datasets were used in the course of this research:
- [USGS Landsat 8 Level 2, Collection 2, Tier 1 imagery](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2) (accessed through the Google Earth Engine interface)
- [Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED) (accessed through the Google Earth Engine interface)
- [WGOM Bathymetry and Backscatter](https://ccom.unh.edu/project/wgom-bathbackscatter)
- [Global Biodiversity Information Facility](https://www.gbif.org/)

**Research data**  
The following files contain species occurrence data for each of the corresponding taxa. The bulk of the data is from GBIF.org. Some observations were added from additional sources (as noted in the tylerAcquisition column), and in some cases the coordinates and coordinate uncertainty of observations originating from GBIF were adjusted (as noted in the tylerGeoreferenceRemarks column).
- [occurrence-agarum-clathratum.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-agarum-clathratum.csv)
- [occurrence-bonnemaisonia-hamifera.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-bonnemaisonia-hamifera.csv)
- [occurrence-codium-fragile.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-codium-fragile.csv)
- [occurrence-colpomenia-peregrina.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-colpomenia-peregrina.csv)
- [occurrence-dasysiphonia-japonica.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-dasysiphonia-japonica.csv)
- [occurrence-saccharina-latissima.csv](https://github.com/c-tyler/wgomMaxent-repository/blob/main/occurrence-saccharina-latissima.csv)

**Research code**  
The following Google Earth Engine JavaScript code was written and used in this research:
- [gee-sentinel](gee-sentinel.md) (details the filtering, processing, and exporting of Sentinel-2 imagery)
- [gee-sentinel_tools](gee-sentinel_tools.md) (defines several functions called in gee-sentinel)
