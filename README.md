# -Land-Use-and-Land-Cover-Change-assessment
Rubeho Mountains – Land Use and Land Cover (LULC) Change Assessment (2016–2025
This project assesses land use and land cover (LULC) changes in the Rubeho Mountains, Tanzania, between 2016 and 2025, with a focus on forest cover dynamics and agricultural expansion.

Methodology and workflow:

   1 Satellite data acquisition: Downloaded and processed Landsat 8 (2016) and Landsat 9 (2025) imagery from USGS EarthExplorer.

  2  Image preprocessing: Generated multiband composites, tested RGB band combinations, applied pansharpening and clipped imagery to the Area of Interest (AOI).

  3  Supervised classification: Applied Maximum Likelihood Classification (MLC) in ArcGIS to classify land cover into five classes: montane forest, forest patches, agricultural land, grassland and bare/degraded land.

 4   Accuracy assessment: Generated random validation points and conducted preliminary visual verification using Google Earth. Due to time constraints, the validation was not completed and a full confusion matrix was not generated.

5    LULC change analysis: Converted classified rasters into polygons, calculated the surface area of each class and quantified changes between 2016 and 2025.

 6   Vegetation and degradation assessment: Used NDVI and Tasseled Cap Transformation (TCC) to explore vegetation condition and potential land degradation. However, these outputs were not considered sufficiently reliable for quantitative LULC area calculations.

Key findings: The analysis indicates an expansion of agricultural land (+540 ha) and grassland (+204 ha), alongside a reduction in montane forest (-186 ha) and forest patches (-57 ha) between 2016 and 2025. These results should be interpreted with caution given the incomplete accuracy assessment and potential classification errors.

Tools: ArcGIS (ArcMap), QGIS, Landsat 8/9, Google Earth and Excel.
