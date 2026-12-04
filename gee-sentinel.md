**About**  
This code was created in Google Earth Engine using JavaScript.  
It details the steps of collecting and sorting Sentinel-2 imagery, processing it, and exporting data pertaining to the Normalized Difference Turbidity Index and the Normalized Difference Chlorophyll Index in the Gulf of Maine.  
Several functions are mapped in this script. They are described in [gee-sentinel_tools](https://github.com/c-tyler/wgomMaxent-repository/blob/main/gee-sentinel_tools.md).  
They were stored in a separate script and called using the require() function.

**Import and filtering**  
The following steps are performed in this section:
- The dataset Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR) is imported
- The dataset is filtered to area of interest (here, an imagined area covering Cape Ann, Massachusetts), and months and years of interest
- Sentinel-2 uses a modified version of the Military Grid Reference System to designate tiles, tile 19TCH will be used as an example here as it encompasses Cape Ann
- The zenith angle is filtered to ensure only daytime images are used

```
var s2 = ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")
var roi = capeann;
var s2collated = s2.filterBounds(roi)
                    .filter(ee.Filter.calendarRange(7,9,'month'))
                    .filter(ee.Filter.calendarRange(2019,2023, 'year'))
                    .filter(ee.Filter.eq('MGRS_TILE', '19TCH'))
                    .filter(ee.Filter.lte('SOLAR_ZENITH_ANGLE', 70))

```

**Imagery processing**  
The following steps are performed in this section:
- The NDTI and NDCI bands are created for each image
- The images are clipped to the region of interest
- Clouds are masked from each image
- The percentage of cloud cover in each clipped image is recorded
- Images with greater than 25% cloud cover are removed from the collection

```
var s2processed = s2collated.map(sentinel_tools.NDexer)
                            .map(function(image{
                                  return image.clip(roi)
                                  })
                            .map(sentinel_tools.S2cloudmasker)
                            .map(function(image){
                                  return sentinel_tools.S@localscore(image, roi)
                                  })
                            .filter(ee.Filter.lte('LOCAL_CLOUD_PERCENT', 25));
```

**Image reduction and export**  
In this section, the following steps are performed:
- The image collection is reduced to a single multiband image containing several summary statistics for each cell
- This image is exported to Google Drive

```
var indices = sentinel_tools.S2cruncher(s2processed)

Export.image.toDrive({
              image: indices,
              description: 'capeAnnIndices',
              region: roi,
              folder: 'output',
              scale: 30
});
```
