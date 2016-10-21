#Outline of Tool Development Approach & Process  

[[Software Specification|Software-Specification]]  

_____   


##Software Specification Software-Specification :  

- Leaflet.js, Openlayers
- GeoDjango, Django
- PostGIS
- Madrona
- Mapbox
- Mapnik


##Opportunities for using cloud based architecture:

Cloud based architecture will be utilized for software requirements where appropriate. Best practices will be observed while utilizing cloud based architecture. Use of cloud servers will improve the speed of site content delivery to users. Use of cloud servers will allow for greater flexibility in number of servers & costs. Costs could change greatly depending on usage and is generally higher than shared hosting. 


##Technical details specific to coding standards:  

Git will be used as the version control tool. Github will host the git repository and facilitate collaboration, communication, documentation, milestones, tasks, and issues. Documentation on Github will provide details for maintaining, changing, and using software.  


##Backend modeling framework  

The software will most likely reside on a Linux machine running the latest version of Apache. The software will run on the Python framework Django. The database will use PostGIS. Web mapping and GIS will utilize Mapbox, Mapnik, GDAL, Leaflet or OpenLayers, GEOS, and other libraries where appropriate. An API will be used to communicate between the server and client.


##Content management  

Content management will occur via an admin dashboard provided through Django. 
  

##Data layer management  

Add or edit trees from an admin dashboard. Trees will be assigned parameters that will make each unique. Tree parameters will be editable. Data will be visualized using assigned parameters. Data will also be downloadable for use in other software.

