# Limes 
Limes plugin is a tool developed by German Archaeological Institute for spatial studies of the Roman frontiers. Entries are available via GeoJSON viewer under this [link](https://github.com/WencelFrohlich/limes/blob/main/archeological_sites.geojson).

# Description
Limes plugin is meant to allow an easy search of Roman military sites across the former Roman empire. It is a SpatialLITE database for which the plugin serves as an interface. The data contained in this database are compilation of Dr. Gabriele Rasbach database and various other sources (all quoted under attribute Literatur/Quellen). 
The interface language is currently German. Other language versions are being developed. The database at hand is currently version 1.0, which means that it contains data mostly from western Roman provinces (almost exclusively Britain now), but the aim is to list all known Roman military sites including auxiliary and legionary forts, naval bases, various types of fortlets, watchtowers, temporary camps and more. 

# How to install QGIS Plugin

Download plugin from this [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and open QGIS. After opening click on "Plugins" -> "Manage and installs Plugins" -> "Install from ZIP" -> select archive downloaded from [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and after click on "Install Plugin".

**Plugin is supported only for QGIS version 3.22 and newer.**

And now you can open plugin from plugin list.

![install_plugin](https://user-images.githubusercontent.com/99670585/160607577-d7ba97c4-1d9d-4cce-8d6c-45ab9f32c6dc.gif)

# Description of attributes

Attributes are sorted in three tabs: **Grundsuche** (General search), **Erweiterte** (advanced search) and **Datierung** (dating)  

**Grundsuche** (General search)

**Allgemeine Suche** : For simplified filtering of archaeological sites, it is possible to enter a text expression that can be used to retrieve the corresponding site. This tool works with attributes: Ort, Antiker Name, Klassifikation, Besatzung Einheit

**Ort** : place, placename (usually in local language)

**Provinz** : Province of the Roman Empire. In version 1.0 the list is up to 117 AD https://en.wikipedia.org/wiki/Roman_province#/media/File:RomanEmpire_117.svg

**Objekt** : type of installation. In version 1.0 the list contains Kleinkastell (fortlet), Temporares Lager (temporary camp), Kastell (auxiliary fort), Vexillationskastell (vexillation fort – basically between the size of an auxiliary fort and legionary fortress) and Legionslager (legionary fortress)
**Pufferzonensuche** : buffer search - see below 
![buffer_search_cropped](https://user-images.githubusercontent.com/99670585/160616965-1e5bd9f0-979b-45de-b8cc-3cbdb230be8b.gif)

**Erweiterte** (advanced search)

**Antiker Name** : Ancient name. Transcription may vary, there can be duplicates and for majority of sites it is unknown

**Grosse** : size of the installation in hectares. Values can be entered in two decimals.

**Annex** : size of the annex if present. Values can be entered in two decimals.

**Umwehrung** : defences. In version 1.0 the list contains Holz-Erde+Stein (timber-earthen construction followed by reconstruction in stone), Unbekannt (unknown), Stein (stone construction) and Holz-Erde (timber-earthen construction)

**Annex** : fortified extension of the Roman fort or camp. Binary expression (Ja-yes/Nein-no) + uncertainty (Nein/Unbekannt)

**Limes** : group of sites forming a frontier. In general, this is a modern concept (Obergermanisch-Raetischer Limes, Antonine Wall etc.)

**Klassifikation** : sites grouped together with different logic than used in case of Limes attribute. E.g. Auxiliary forts alongside the Roman road are considered as related to it (Iter __ according the Antonine Itinerary (link) https://la.wikisource.org/wiki/Itinerarium_Antonini_Augusti)

**Besatzung** : garrison. In version 1.0 the list contains Cohors Peditata (auxiliary infantry), Ala (auxiliary cavalry), Legio (legion), Flotte (fleet), Cohors Equitata (mixed auxiliary unit) and Numerus (Numeri, another type of auxiliary unit)

**Besatzung Einheit** : unit. Cohors Peditata – Cohors “latin number” “epitome”, Legio – Legio “latin number” “epitome”, Ala “latin number” “epitome”, Flotte – Classis “name of a province”, Cohors Equitata – Cohors “latin number” “epitome” “Equitata”, Numerus – Numerus “epitome”

**Datierung**
Separate entries for construction (Anfnang) and abandonment (Ende) of the installations. For each of them can be used a time span limited between – 500 and 1000. Optionally can be also filled the estimated precision of dating (Ganauigkeit) - +/- 5 – 10 Jahren (+/- 5 – 10 years), +/- 1 Jahr (+/- 1 year) and nicht sicher (uncertain)

As an alternative to the box search is also present the Expression Input. This tool is entirely optional and recommended only for experienced QGIS users. User can build his own search expression or edit the one constructed via filling the boxes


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


## Another search examples

Other inputs are comboxes with multiple selections, text and numeric inputs. For each of the inputs there is a tooltip to explain the purpose.

# Credits

Michal Dyčka - data manager

Václav Fröhlich - plugin developer

Petr Vybral - plugin developer

# Citation

Dyčka, M. – Fröhlich, V. – Vybral, P. (year): Limes. Version (version) URL: https://github.com/WencelFrohlich/limes [last accessed: date]
