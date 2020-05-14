## Background
R scripts have been developed that access various data sources and re-formats it in a manner that is (largely) aligned to CASM requirements.

CASM - Contaminant Allocation and Simulation Model enables estimation of contaminant loads and concentrations in waterways. It is a product of Streamlined Environmental, developed by Dr Tim Cox. Details are available from the [Streamlined modelling web page](https://streamlined.co.nz/our-services/modelling/).

CASM requires details of the stream network being simulated, the point source loads, the diffuse loads, and the locations of measurement sites with flow rates and measured loads.

## CASM pre-processor
There are four primary input requirements:
1. Stream network
1. Point sources of contaminants
1. Diffuse sources of contaminants
1. Measurement Sites

These data are provided as sheets in an excel workbook.

### Stream network
The stream network is created from the [River Environment Classification Version 2 (REC V2).](https://niwa.co.nz/freshwater-and-estuaries/management-tools/river-environment-classification-0).  
All points that need to be on the network are identified, together with their nearest REC V2 reach number (i.e. the "nzsegment" attribute). Currently associating the reach with a point is a manual job, as the locational uncertainty of the reaches can lead to incorrect associations if it is done automatically.

The script has a function (DownstreamReachFinder) which crawls down the REC network from every point in the CASM network. All these downstream networks are combined (with duplicates discarded) to provide the minimal CASM network.  
The function "NetworkLabeler" allocates a label for each tributary of the network. This is done by crawling up the network from each outlet. The outlet tributary is labelled 1. When a junction is met the downstream label is applied to the largest tributary (based on the length-to-the-headwater REC attribute). Branch tributaries are given new labels and the process continues. 
The function "ReachLabelerEach" adds a prefix to the labels of each independent network (i.e. a sub-network that has its own outlet reach) with the real-world name of the outlet. This uses a manually-prepared lookup table of outlet REC reach numbers and names.
  
The function "TributaryConnectionCreator" calculates the location of stream junctions. Locations are provided as the distance downstream of the connected tributary to its origin. Note, this is different to the actual CASM requirement which uses a distance upstream to some arbitrary point.  
The result of all this is a table of tributary labels with the name of their connecting tributary, and the distance to it. This is provided as a sheet in the resulting Escel workbook.

The function "CASMNodeTablePreparer" calculates the location of any CASM node on the CASM network using the same location system as above.

The function "LeachRateRasterCreator" combines independent data sources of climate, land use, irrigation and soil properties, and uses them to lookup leach rates based on a Ministry of Primary Industries designation. The processing is carried out at a 250 m x 250 m grid scale.

### Point sources
Point source data is required to be provided as a csv file providing the name, the REC V2 reach id  ("nzsegment" attribute), and the load (in kg/year).  
The locations of the points with respect the labeled minimal network are found, and this is provided together with the site name, the load and the tributary label as a sheet in the resulting Excel workbook.
### Measurement sites
Measurement site data are provided as an Rdata object with site name, REC V2 reach id ("nzsegment" attribute), measured load (mean annual), and the upper and lower bounds of the measured load.  
Mean flow at these sites is extracted from an RECV2 lookup table.  
The locations of the points with respect the labeled minimal network are found.  
The site name, location, tributary label, mean flow, load, upper bound, lower bound are all provided as a sheet in the resulting Excel workbook.
### Diffuse sources
For client requirements, diffuse sources are associated with pre-defined "sub-management zones" and differing classes of land use and land use capability (LUC). Land use is how the land is actually used. Land use capability is an objective numerical classification of land based on its physiography to provide an indication of how suitable it is for intensive land use types.  
A spatial shapefile of the intersection of submanagement zones, landuse and LUC was provided. A new sub-zone/landuse/LUC attribute was created. Each of these combined classes were considered a separate leach source. The areas of each of these combined classes were found.   
Leach rates for the whole domain were determined through use of a look up table which considered landuse, climate, plant available water depth (PAW), whether or not land was irrigated and whether or not land was irrigable.
Spatial data were available for each of these predictors as polygon shapefiles. These were converted to 1 km x 1 km grids. The predictor values for each grid point were compared to the leach rate look up table,enabling a grid of leach rates to be created.  
The average value of the leach rate grid within each of the sub-zone/landuse/LUC polygons was found.  
The location of each sub-zone with respect the minimal stream network was found and associated with the related sub-zone/landuse/LUC. The muliple landuse/LUC classes within a sub-zone were then separated by an arbitrary 0.01 km  to ensure that they did not connect the network at the same point (a CASM requirement).  
The sub-zone/landuse/LUC class name, location, tributary label, area,  and leach rate were provided as a sheet in the resulting Excel workbook.
## CASM post processor
The post-processor is intended to provide tables and graphs of the CASM simulation output.
