**About**  
These functions were created in Google Earth Engine using JavaScript.  
They are used in [gee-sentinel](gee-sentinel.md).  
They were stored in a separate script and called using the require() function.  
Each function is intended to work with images or image collections drawing from this dataset: [Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED).  
Within Google Earth Engine, the data can be imported from the following location:

```
ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")
```

**NDexer**  
This function is intended to be mapped over a collection of images.  
The function performs the following steps:
- It applies the 0.0001 scaling factor associated with the red, red edge, and green bands to those bands
- It creates the Normalized Difference Turbidity Index band from the red and green bands
- It creates the Normalized Difference Chlorophyll Index band from the red and red edge bands
- It returns the original image with the NDTI and NDCI bands appended

```
exports.NDexer = function(image){
          var bandconv = image.select(['B[1-8]', 'B8A', 'B9', 'B1[1-2]']).multiply(0.0001)
          var ndti = bandconv.expression('(RED - GREEN)/(RED + GREEN)',
                                          {'RED': bandconv.select('B4'),
                                          'GREEN': bandconv.select('B3')}).rename('ndti');
          var ndci = bandconv.expression('(REDGE - RED)/(REDGE + RED)',
                                          {'REDGE': bandconv.select('B5'),
                                          'RED': bandconv.select('B4')}).rename('ndci');

          return image.addBands(bandconv, null, true).addBands(ndti).addBands(ndci);
};
```

**S2cloudmasker**  
This function is intended to be mapped over a collection of images.  
The function performs the following steps:
 - It calls the quality assurance band 'QA60'
 - It selects bit 10, which identifies cloud cover, and bit 11, which identifies cirrus cloud cover
 - It creates a mask to remove cells where clouds are identified
 - It returns the original image with the mask applied

```
exports.S2cloudmasker = function(image){
      var cloudbit = 1 << 10
      var cirrusbit = 1 << 11
      var qaband = image.select('QA60');
      var s2skymask = qaband.bitwiseAnd(cloudbit).eq(0)
                            .and(qaband.bitwiseAnd(cirrusbit).eq(0));

      return image.updateMask(s2skymask);
};
```
**S2localscore**  
This function is intended to be mapped over a collection of images after **S2cloudmasker** has been used.  
The function performs the following steps:
 - It counts the amount of cells currently present (after the cloud mask was applied)
 - It removes the cloud mask and counts the total number of cells
 - It calculates the percentage of cells that were masked
 - It returns the original image with this percentage included as a property called 'LOCAL_CLOUD_PERCENT'

```
exports.S2localscore = function(image, roi){
    var cloudcount = image.select('B4').reduceRegion({
                                      reducer: ee.Reducer.count(), geometry: roi, scale: 30, maxPixels: 1e9
                                      }).get('B4');
    var totalcount = image.select('B4').unmask().reduceRegion({
                                      reducer: ee.Reducer.count(), geometry: roi, scale: 30, maxPixels: 1e9
                                      }).get('B4');
    var cloudpercent = ee.Number(1)
                          .subtract(ee.Number(cloudcount).divide(totalcount))
                          .multiply(100);

    return image.set('LOCAL_CLOUD_PERCENT', cloudpercent)
};
```

**S2cruncher**  
This function is intended to be applied to a collection of images to reduce it to a single raster of summary statistics.  
The function performs the following steps:
 - It records the amount of images in the collection
 - It identifies all MGRS tiles used, as a form of quality assurance (following the procedures in [gee-sentinel.md](gee-sentinel.md), only one tile *should* appear in a given collection) 
 - It calculates the mean 'LOCAL_CLOUD_PERCENT' of the collection (from function **S2localscore**)
 - It counts the number of images each included from the Sentinel-2A and Sentinel-2B satellites
 - It creates a reducer that will calculate the median, mean, standard deviation, raster count, minimum, and maximum value of each band
 - It selects only the NDTI and NDCI bands (from function **NDexer**) and applies the reducer to those bands
 - It separates and renames the reduced bands
 - It subtracts the minimum values from the maximum values to identify a range for NDTI and NDCI
 - It converts the raster count band (named 'valid_cells') to double format (multiband images must have uniform data types to be exported)
 - It produces an image with the median, mean, standard deviation, maximum, minimum, range, and raster count bands for each index
 - It returns this image with the list of MGRS tiles, collection size, number of images by each satellite, and mean cloud percent properties attached

```
exports.S2cruncher = function(imageCollection){
      var collength = imageCollection.size();
      var tiles = imageCollection.aggregate_array('MGRS_TILE').distinct();
      var meancloud = imageCollection.aggregate_mean('LOCAL_CLOUD_PERCENT')
                            .multiply(1000).round().divide(1000);
      var satlist = imageCollection.aggregate_array('SPACECRAFT_NAME');
        var count2a = satlist.frequency('Sentinel-2A');
        var count2b = satlist.frequency('Sentinel-2B');
      var multiReducer = ee.Reducer.median()
                                    .combine({reducer2: ee.Reducer.mean(), sharedInputs: true})
                                    .combine({reducer2: ee.Reducer.stdDev(), sharedInputs: true})
                                    .combine({reducer2: ee.Reducer.count(), sharedInputs: true})
                                    .combine({reducer2: ee.Reducer.minMax(), sharedInputs: true});
      var sVals = imageCollection.select(['ndti', 'ndci']).reduce({reducer: multiReducer});
      var ndtiCut = sVals.select('ndti_median', 'ndti_mean', 'ndti_stdDev', 'ndti_max', 'ndti_min')
      var ndtiRange = sVals.select('ndti_max').subtract(sVals.select('ndti_min')).rename('ndti_range');
      var ndtiAll = ndtiCut.addBands(ndtiRange);
      var ndciCut = sVals.select('ndci_median', 'ndci_mean', 'ndci_stdDev', 'ndci_max', 'ndci_min');
      var ndciRange = sVals.select('ndci_max').subtract(sVals.select('ndci_min')).rename('ndci_range');
      var ndciAll = ndciCut.addBands(ndciRange);
      var cellCount = sVals.select('ndti_count').toDouble().rename('valid_cells')
      var combined = ndtiAll.addBands(ndciAll).addBands(cellCount);
      var image = combined.set('MGRS_TILES', tiles)
                          .set('IMAGE_TOTAL', collength)
                          .set('LOCAL_CLOUD_PERCENT_MEAN', meancloud)
                          .set('SENTINEL-2A_RECORDS', count2a)
                          .set('SENTINEL-2B_RECORDS', count2b);

      return image;
  };
```
