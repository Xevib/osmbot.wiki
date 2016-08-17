# /search - Search in OSM

## Description
With this command you can search OpenStreetMap data in Nominatim, at most ten results.

## How to use
### Simple search
You can type the command search with words to search (search term). It isn't necessary to type the first letter for places in capital letters. If you want to search **New York**, you can type:
```
/search new york
```
Returns results for «New York».

### Searches and languages
OpenStreetMap database is multingual, some places are tagged in more than one language. In this case, you can search in the language that you want. If you are searching for **Slovenia** country, you can type:
```
/search Slovenia
```
Or you also can type:
```
/search Slovenija
```
Results are different, but both can find Slovenija (country).

Even you can type something like this (Slovenija in Persian):
```
/search اسلوونی
```
And you get the same result: Slovenija.

### Better results
You can use **commas** for better results. Simple example, if you want to search **Central Park in New York**, you can type:
```
/search central park
```
But will get some results for «Central Park» in USA, UK and China. You can get better results typing:
```
/search central park, usa
```
Now, all the results are for United States of America. But you can get a better result typing:
```
/search central park, manhattan, usa
```

## Follow links
### Map
Following this link you open the element searched in [OpenStreetMap](http://www.openstreetmap.org) webpage on a browser, or in smartphones you can open the link in OpenStreetMap specific apps like [OsmAnd](http://osmand.net/).

### /details<_OSM_type_><_OSM_ID_>
Following this link, you receive a message with relevant tags. Please see the [[/details - Info with OSM ID|details]] section.
* <_OSM_type_> refers to [three elements in OpenStreetMap](http://wiki.openstreetmap.org/wiki/Elements): ![](http://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/15px-Osm_element_node.svg.png) **nod** (node), ![way](http://wiki.openstreetmap.org/w/images/thumb/e/ee/Osm_element_way.svg/15px-Osm_element_way.svg.png) ![closed way](http://wiki.openstreetmap.org/w/images/thumb/3/38/Osm_element_closedway.svg/15px-Osm_element_closedway.svg.png) ![area](http://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/15px-Osm_element_area.svg.png) **way** or ![](http://wiki.openstreetmap.org/w/images/thumb/4/48/Osm_element_relation.svg/15px-Osm_element_relation.svg.png) **rel** (relation).
* <_OSM_ID_> refers to unique number to identify an element in OpenStreetMap.

### /phone<_OSM_type_><_OSM_ID_>
Following this link, you receive a message with phone number. We get phone number from the value in [key:phone](http://wiki.openstreetmap.org/wiki/Key:phone) in OpenStreetMap. If everything it's OK, in smartphones you can press over the phone number to call.

## Tags with icons
Results show an emoji if the key=value for the result is defined in [typeemoji.py](https://github.com/Xevib/osmbot/blob/master/bot/typeemoji.py).
You can see all tags with icon (emoji) with command ```/legend```, more info on [[/legend - Emojis for each key=value|legend]].

## Screenshots
<img src="http://wiki.openstreetmap.org/w/images/thumb/d/d8/Search_osmbot.jpg/360px-Search_osmbot.jpg" width="250">

## How it works
**Nominatim** is a search engine for OpenStreetMap data. The bot shows results from Nominatim search. You can see the page [«Nominatim» in OSM wiki](http://wiki.openstreetmap.org/wiki/Nominatim) (documentation) and can report problems with results in [this page](https://nominatim.openstreetmap.org) (button **«About&Help»** on right-top corner).

This is the same search system that uses the official OpenStreetMap webpage: www.openstreetmap.org .