# Building the AR Draw + Measure Experience with UNITY 3D and Integrating it with the present MapMint4ME App
* Author - [Sourav Singh](https://wiki.osgeo.org/wiki/User:Srvsi)
* Mentors - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Rajat Shinde](https://wiki.osgeo.org/wiki/User:RajatShinde), [Venkatesh Raghavan](https://wiki.osgeo.org/wiki/Venkatesh_Raghavan), [Sittichai choosumrong](https://wiki.osgeo.org/wiki/Sittichai_choosumrong), Samuel Souk aloun
* Organization - [MapMint](http://mapmint.com/), [OSGeo](https://www.osgeo.org/)
* Developer Community - [The ZOO Project](http://www.zoo-project.org/)

## About MapMint:
MapMint is a geographic information system (GIS) software on the Internet that facilitates spatial data infrastructures (SDI) deployment. The SDI provides a basis for spatial data discovery, evaluation, and application for users. For this specific project, SDI consists of two parts tools MapMint web application and the MapMint4ME android application and data, which includes GPS location, uploaded images, and files. MapMint centralizes the process thus simplifying various GIS and WebGIS functionality. Different functionality provided by the application based on user rights are :

  * Importing and storing vector and raster GIS data: Vector data are a representation of real-world data using points, lines, and polygons. This representation makes it easier to query and create a topographic relationship between objects in the image. Raster data consist of a matrix of cells (or pixels) where each cell value represents information.
  * Support for querying and publishing geographic data using WFS, WMS, and WMTS standards: The Open Geospatial Consortium (OGC) Web Feature Service (WFS) interface standard allows a request geospatial features across the web using platform-independent calls. Web Map Service (WMS) is also a standard protocol developed by OGC for serving georeferenced maps over the internet. Web Map Tile Service (WMTS) shows pre-rendered or run-time computed georeferenced map tiles over the internet example google maps
  * Support for composing and storing maps: The application allows the user to compose and store maps as the project (map files), configure and generate mapping applications, and run the cartographic portal along with viewing and sharing maps

### About MapMint4ME:
MapMint4ME is an android application for the MapMint web service. The android application is built on top of ZOO-Project. ZOO-Project is an open WPS platform. ZOO-Project acts as SDI for the android application and gives users convenience to built their map and application using MapServer and GDAL. The android application MapMint4ME is built on MapMint, so the structure of the data storage and processing is the same, and thus, it is essential to understand the architecture of MapMint.

## Idea about the project:
The Idea is basically about enhancing the Augmented Reality experience in the present MapMint4ME project by building the AR Draw + Measure Experience in UNITY 3D and adding the unity project as a library in the MapMint4ME Android project with better UI and UX parts.

AR Draw - It’s an AR experience that just lets you draw simple lines using a line renderer in 3D space by touching your screen with a single finger or can be with multiple fingers and moving the phone around the space.

## MapMint4ME Before Google Summer of Code 2021:
Before this, the MapMint4ME project was introduced with Augmented Reality experiences. In the previous year, the developer implemented the AR capabilities with the MapMint4ME project in Java native code and AR core plugin.

## What we have done new or added to the project in Google Summer of Code 2021:
Our project focused on shifting the AR experience written in native android app with java to building the AR Draw experience in UNITY 3D with the below-mentioned features and Add that to the android project as a library to it:
  * Drawing over the recognized plane (Horizontal or Vertical Plane).
  * Line width adjuster.
  * Video Recording while drawing.
  * Multicolor options for lines.
  * One or multiple fingers touch draw ability.

**Look more about the Project Here**: [Link](https://github.com/srvsingh1962/ARDraw-MM4ME/blob/main/README.md)

## Future Opportunities:
After bringing this AR project to UNITY 3D it opens endless opportunities in the future to all the UNITY developers who are willing to contribute in Open Source. Some of the opportunities are adding multiplayer support to the AR experience, Auto straightening the drawn line to make them perfect, and record the data about lines to the Mapmint server as an anchor.

## How to start or setup guide:
This readme tells you about how can you kick start with the project and build & Contribute from your local machine: [Guide](https://github.com/srvsingh1962/ARDraw-MM4ME/blob/main/README.md)

## Links:
* [AR Draw Project Doc](https://github.com/srvsingh1962/ARDraw-MM4ME/blob/main/README.md)
* [UNITY 3D Project Repository](https://github.com/srvsingh1962/ARDraw-MM4ME)
* [MM4ME Parent Repository](https://github.com/mapmint/MapMint4ME)
* [MM4ME Project Repository](https://github.com/srvsingh1962/MapMint4ME)
* [Project Wiki Page](https://wiki.osgeo.org/wiki/GSoC_2021_Building_the_AR_Draw_Experience_with_UNITY_3D_and_Integrating_it_with_the_present_MapMint4ME_App)
* [Demo Video Examples](https://drive.google.com/drive/folders/1s6zhEX3iMFHdTDHKqXPMzgBqAieI8OBt?usp=sharing)