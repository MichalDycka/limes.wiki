# Limes 
This QGIS plugin is for filtering and downloading ancient Rome military sites
Sites is aviable via GeoJSON viewer [link](https://github.com/WencelFrohlich/limes/blob/main/archeological_sites.geojson).

# Description
Open access database of Roman military installations alongside the frontiers of the Roman Empire (Limes). Included are forts and camps as well as smaller installations like watchtowers and fortlets. Where possible, dating and spatial reference are included together with basic classification and information about garrison.

# How to install QGIS Plugin

Download plugin from this [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and open QGIS. After opening click on "Plugins" -> "Manage and installs Plugins" -> "Install from ZIP" -> select archive downloaded from [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and after click on "Install Plugin".

**Plugin is supported only for QGIS version 3.22 and newest.**

At now you can open plugin from plugin list.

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

![general_search_cropped](https://user-images.githubusercontent.com/99670585/160615205-043263f1-bb50-4620-a9ba-3c8ba6581fba.gif)

The plugin is able to filter individual sites using the summaries and buffer sizes in kilometers. To get the correct result, you need to specify the coordinates in WGS84. The coordinates can be easily obtained by right-clicking on the map in QGIS.

## Another search examples

Here will be GIF images 

Other inputs are comboxes with multiple selections, text and numeric inputs. For each of the inputs there is a tooltip to explain the purpose.

# Credits

Michal Dyčka - data manager

Václav Fröhlich - plugin developer

Petr Vybral - plugin developer

# Citation

Dyčka, M. – Fröhlich, V. – Vybral, P. (year): Limes. Version (version) URL: https://github.com/WencelFrohlich/limes [last accessed: date]
