# Limes 
Limes plugin is a tool developed by German Archaeological Institute (DAI) for spatial studies of the Roman frontiers. Entries are available via GeoJSON viewer under this [link](https://github.com/WencelFrohlich/limes/blob/main/archeological_sites.geojson).

# Description
Limes plugin is meant to allow an easy search of Roman military sites across the former Roman Empire. It is a SpatialLITE database for which the plugin serves as an interface. The data contained in this database are compilation of Dr. Gabriele Rasbach database and various other sources (all quoted under attribute Literatur/Quellen). The interface language is currently German. Other language versions are being developed. The database at hand is currently version 1.0, which means that it contains data mostly from western Roman provinces (almost exclusively current United Kingdom and Germany), but the aim is to list all known Roman military sites including auxiliary and legionary forts, naval bases, various types of fortlets, watchtowers, temporary camps and more across the former Roman Empire. 

# How to install QGIS Plugin

**Plugin is supported only for QGIS version 3.22 and newer.**

Download plugin from this [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and open QGIS. After opening click on "Plugins" -> "Manage and installs Plugins" -> "Install from ZIP" -> select archive downloaded from [link](https://github.com/WencelFrohlich/limes/blob/main/limes.zip) and after click on "Install Plugin".

And now you can open plugin from plugin list. For easy installation just follow the GIF below!

![install_plugin](https://user-images.githubusercontent.com/99670585/161032088-72ad37ef-90fc-46ad-bfea-ea6a2aa758d5.gif)

# Description of attributes

Attributes are sorted in three tabs: **Grundsuche** (basic search), **Erweiterte** (advanced search) and **Datierung** (dating). Attributes can be combined within individual tabs and between them. For details see Expression Input and GIF below!

## **Grundsuche** (basic search)

**Allgemeine Suche** : For simplified filtering of archaeological sites, it is possible to enter a text expression that can be used to retrieve the corresponding sites. This tool works with attributes: Ort, Antiker Name, Klassifikation, Besatzung Einheit.

![general_search](https://user-images.githubusercontent.com/99670585/161032200-ea3c1db9-37c9-421a-bc65-5044072548a1.gif)

**Ort** : place, placename (usually in local language)

**Provinz** : Province of the Roman Empire. In version 1.0 the list is up to [117 AD](https://en.wikipedia.org/wiki/Roman_province#/media/File:RomanEmpire_117.svg)

**Objekt** : type of installation. In version 1.0 the list contains Kleinkastell (fortlet), Temporares Lager (temporary camp), Kastell (auxiliary fort), Vexillationskastell (vexillation fort – basically between the size of an auxiliary fort and legionary fortress) and Legionslager (legionary fortress)

**Pufferzonensuche** : buffer search - The plugin is able to filter individual sites using the summaries and buffer sizes in kilometers. To get the correct result, you need to specify the coordinates in WGS84. The coordinates can be easily obtained by right-clicking on the map in QGIS. See GIF below!

![buffer_search](https://user-images.githubusercontent.com/99670585/161033585-82090fd2-30ff-4fca-b373-707e4f8a2e26.gif)

## **Erweiterte** (advanced search)

**Antiker Name** : Ancient name. Transcription may vary, there can be duplicates and for majority of sites it is unknown

**Grosse** : size of the installation in hectares. Values can be entered in two decimals.

**Annex** : size of the annex if present. Values can be entered in two decimals.

**Umwehrung** : defences. In version 1.0 the list contains Holz-Erde+Stein (timber-earthen construction followed by reconstruction in stone), Unbekannt (unknown), Stein (stone construction) and Holz-Erde (timber-earthen construction)

**Annex** : fortified extension of the Roman fort or camp. Binary expression (Ja-yes/Nein-no) + uncertainty (Nein/Unbekannt)

**Limes** : group of sites forming a frontier. In general, this is a modern [concept](https://en.wikipedia.org/wiki/Roman_military_frontiers_and_fortifications) (Obergermanisch-Raetischer Limes, Antonine Wall etc.)

**Klassifikation** : sites grouped together with different logic than used in case of Limes attribute. E.g. Auxiliary forts alongside the Roman road are considered as related to it (Iter __ according the [Antonine Itinerary](https://la.wikisource.org/wiki/Itinerarium_Antonini_Augusti) or watchtowers alongside the continental limes can be related to its relevant [section ](https://de.wikipedia.org/wiki/Kastell_Seckmauern#Limesverlauf_zwischen_den_Kastellen_Seckmauern_und_L%C3%BCtzelbach) or milecastles are numbered according to their positions on [Hadrian’s Wall](https://de.wikipedia.org/wiki/Meilenkastelle_und_Wachtürme_am_Hadrianswall#Meilenkastelle). 

**Besatzung** : garrison. In version 1.0 the list contains [Cohors Peditata](https://de.wikipedia.org/wiki/Kohorte#R%C3%B6mische_Kaiserzeit) (auxiliary infantry), [Ala](https://de.wikipedia.org/wiki/Ala_(Milit%C3%A4r)#Kaiserzeit) (auxiliary cavalry), [Legio ](https://de.wikipedia.org/wiki/R%C3%B6mische_Legion#Die_Legion_der_fr%C3%BChen_und_hohen_Kaiserzeit_(27_v._Chr._bis_284_n._Chr.))(legion), [Flotte ](https://de.wikipedia.org/wiki/R%C3%B6mische_Marine#Die_Flottillen)(fleet), [Cohors Equitata ](https://de.wikipedia.org/wiki/Kohorte#Römische_Kaiserzeit)(mixed auxiliary unit) and [Numerus ](https://de.wikipedia.org/wiki/Numerus_(Hilfstruppe))(Numeri, another type of auxiliary unit)

**Besatzung Einheit** : unit.

Cohors Peditata – _Cohors_ “latin number” “epitome” e.g. _Cohors II Lingonum_

Legio – _Legio_ “latin number” “epitome” e.g. _Legio II Augusta_

Ala – _Ala_ “latin number” “epitome” e.g. _Ala I Pannoniorum Sabiniana_

Flotte – _Classis_ “name of a province” e.g. _Classis Britannica_

Cohors Equitata – _Cohors_ “latin number” “epitome” “Equitata” e.g. _Cohors II Delmatarum Equitata_

Numerus – _Numerus_ “epitome” e.g. _Numerus Brittonum Elantiensium_

## **Datierung** (dating)
Separate entries for construction (Anfnang) and abandonment (Ende) of the installations. For each of them can be used a time span limited between – 500 and 1000. Optionally can be also filled the estimated precision of dating (Ganauigkeit):
+/- 5 – 10 Jahren (+/- 5 – 10 years)
+/- 1 Jahr (+/- 1 year) 
nicht sicher (uncertain)

## Expression Input

As an alternative to the box search is also present the **Expression Input** (see GIF under Allgemeine Suche). This tool is entirely optional and recommended only for experienced QGIS users. User can build his own search expression or edit the one constructed via filling the boxes

# Credits

Michal Dyčka - data manager

Václav Fröhlich - plugin developer

Petr Vybral - plugin developer

# Citation

Dyčka, M. – Fröhlich, V. – Vybral, P. (year): Limes. Version (version) URL: https://github.com/WencelFrohlich/limes [last accessed: date]
