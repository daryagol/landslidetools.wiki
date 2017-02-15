## Calculate Arias intensity for study area

The tool offers a simplified calculation of Arias intensity over an area (= extent of the output raster) based on an empirical formula. Arias intensity is the mass of shaking. The intensity of shaking is assumed to be influenced by two parameters: the earthquake magnitude and the distance from the epicenter. The "Calculate Arias intensity for the study area" tool calculates how many times a given pixel experienced shaking. For each earthquake, the affected area is determined as a circle with the radius R. By default, the following formula is used:

log(R) = 0.54 * M - 1.8, where M is the earthquake magnitude. 

The user can change the formula coefficients, depending on the area they are working in. 

The output raster must exists on the file system; the file will be overwritten. The result is not loaded to the QGIS project immediately but has to be opened via the "Add Raster Layer" dialog. 