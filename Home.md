Welcome to the parcel_subdivsion wiki!

# Purpose of the package 
This package serves the following purposes -
1. Finding inconsistency between parcel subdivision register and parcel database
 * Get list of duplicate parcels in parcel database
 * Get list of duplicate parcels in parcel subdivision register
 * Get list of missing parcels in parcel database
 * Get list of dead parcels in parcel database 
2. Getting parcel profile (parcel history) of a parcel

# File structure of package:
* cadastre                              - Folder contains python modules useful in extracting information from parcel database and subdivision register
  * parcel_database.py                  - Module related to parcel database
  * parcel_subdivision_register.py      - Module related to parcel subdivision register
  * register_and_database.py            - Module relates to combination of parcel subdivision register and database  

* conversion                            - Folder contains python modules relates to file conversion and constructing path
  * construct_path.py                   - Module related to constructing p
  * register_conversion.py              - Module for converting subdivision register excel file to panda dataframe and then to register object
  * shapefile_conversion.py             - Module for converting database in shapefile format to geodataframe and then to database object

* venv                                  - Folder for virtual environment


 