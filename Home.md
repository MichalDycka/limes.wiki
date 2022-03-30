# Limes 
Limes plugin is a tool developed by German Archaeological Institute for spatial studies of the Roman frontiers. Entries are available via GeoJSON viewer under this [link](https://github.com/WencelFrohlich/limes/blob/main/archeological_sites.geojson).

# Description
Limes plugin is meant to allow an easy search of Roman military sites across the former Roman empire. It is a SpatialLITE database for which the plugin serves as an interface. The data contained in this database are compilation of Dr. Gabriele Rasbach database and various other sources (all quoted under attribute Literatur/Quellen). 
The interface language is currently German. Other language versions are being developed. The database at hand is currently version 1.0, which means that it contains data mostly from western Roman provinces (almost exclusively Britain now), but the aim is to list all known Roman military sites including auxiliary and legionary forts, naval bases, various types of fortlets, watchtowers, temporary camps and more. 

# How to install QGIS Plugin

Download plugin from this [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and open QGIS. After opening click on "Plugins" -> "Manage and installs Plugins" -> "Install from ZIP" -> select archive downloaded from [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and after click on "Install Plugin".

**Plugin is supported only for QGIS version 3.22 and newest.**

And now you can open plugin from plugin list.

![install_plugin](https://user-images.githubusercontent.com/99670585/160607577-d7ba97c4-1d9d-4cce-8d6c-45ab9f32c6dc.gif)

# Tutorials and typical examples of use

## Filteing by "Allgemeine Suche" (General Search)

![general_search_cropped](https://user-images.githubusercontent.com/99670585/160611952-0e5f08bc-1af0-4a6d-b9b4-376b820cae9d.gif)

For simplified filtering of archaeological sites, it is possible to enter a text expression that can be used to retrieve the corresponding site.
This tool works with attributes:
* Ort
* Antiker Name
* Klassifikation
* Besatzung_Einheit

## Filteing by coordinates


The plugin is able to filter individual sites using the summaries and buffer sizes in kilometers. To get the correct result, you need to specify the coordinates in WGS84. The coordinates can be easily obtained by right-clicking on the map in QGIS.

![buffer_search_cropped](https://user-images.githubusercontent.com/99670585/160616965-1e5bd9f0-979b-45de-b8cc-3cbdb230be8b.gif)

## Another search examples

Other inputs are comboxes with multiple selections, text and numeric inputs. For each of the inputs there is a tooltip to explain the purpose.

# Credits

Michal Dyčka - data manager

Václav Fröhlich - plugin developer

Petr Vybral - plugin developer

# Citation

Dyčka, M. – Fröhlich, V. – Vybral, P. (year): Limes. Version (version) URL: https://github.com/WencelFrohlich/limes [last accessed: date]
