# /raw - All raw data with OSM ID

## Description
This command returns **all data** info in OpenStreetMap tags for one element.

## How to use
For execute this command, you need to type:
```
/raw<OSM_type><OSM_ID>
```
* <_OSM_type_> refers to [three elements in OpenStreetMap](http://wiki.openstreetmap.org/wiki/Elements): ![](http://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/15px-Osm_element_node.svg.png) **nod** (node), ![way](http://wiki.openstreetmap.org/w/images/thumb/e/ee/Osm_element_way.svg/15px-Osm_element_way.svg.png) ![closed way](http://wiki.openstreetmap.org/w/images/thumb/3/38/Osm_element_closedway.svg/15px-Osm_element_closedway.svg.png) ![area](http://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/15px-Osm_element_area.svg.png) **way** or ![](http://wiki.openstreetmap.org/w/images/thumb/4/48/Osm_element_relation.svg/15px-Osm_element_relation.svg.png) **rel** (relation).
* <_OSM_ID_> refers to unique number to identify an element in OpenStreetMap.

## Raw data in OpenStreetMap
If you go to [OpenStreetMap website](http://www.openstreetmap.org) and search something, when you select your search you can view all raw data in left border. This is an example for **Paris**, you can see it [here](http://www.openstreetmap.org/relation/7444).

<img src="http://wiki.openstreetmap.org/w/images/thumb/6/6a/Raw_paris.png/1000px-Raw_paris.png" width="700">

At the end of tags, you can see **«Download XML»** link. This link shows all the tags for one element, the same that the command ```/raw```. You can see this example for **Paris** [here](http://www.openstreetmap.org/api/0.6/relation/7444).

<img src="http://wiki.openstreetmap.org/w/images/thumb/3/3a/Raw_xml.png/1000px-Raw_xml.png" width="700">

## Screenshots

## How it works
Now, ```/raw``` command runs without template: https://github.com/Xevib/osmbot/blob/master/bot/osmbot_blueprint.py#L620