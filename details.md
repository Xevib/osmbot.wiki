# /details - Info with OSM ID

## Description
This command returns data info in OpenStreetMap tags for one element.

## How to use
For execute this command, you need to type:
```
/details<OSM_type><OSM_ID>
```
* <_OSM_type_> refers to [three elements in OpenStreetMap](http://wiki.openstreetmap.org/wiki/Elements): ![](http://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/15px-Osm_element_node.svg.png) **nod** (node), ![way](http://wiki.openstreetmap.org/w/images/thumb/e/ee/Osm_element_way.svg/15px-Osm_element_way.svg.png) ![closed way](http://wiki.openstreetmap.org/w/images/thumb/3/38/Osm_element_closedway.svg/15px-Osm_element_closedway.svg.png) ![area](http://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/15px-Osm_element_area.svg.png) **way** or ![](http://wiki.openstreetmap.org/w/images/thumb/4/48/Osm_element_relation.svg/15px-Osm_element_relation.svg.png) **rel** (relation).
* <_OSM_ID_> refers to unique number to identify an element in OpenStreetMap.

## Follow links
### /raw<_OSM_type_><_OSM_ID_>
Following this link, you receive a message with all data tags in OSM. Please see the [[/raw - All raw data with OSM ID|raw]] section.
* <_OSM_type_> refers to [three elements in OpenStreetMap](http://wiki.openstreetmap.org/wiki/Elements): ![](http://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/15px-Osm_element_node.svg.png) **nod** (node), ![way](http://wiki.openstreetmap.org/w/images/thumb/e/ee/Osm_element_way.svg/15px-Osm_element_way.svg.png) ![closed way](http://wiki.openstreetmap.org/w/images/thumb/3/38/Osm_element_closedway.svg/15px-Osm_element_closedway.svg.png) ![area](http://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/15px-Osm_element_area.svg.png) **way** or ![](http://wiki.openstreetmap.org/w/images/thumb/4/48/Osm_element_relation.svg/15px-Osm_element_relation.svg.png) **rel** (relation).
* <_OSM_ID_> refers to unique number to identify an element in OpenStreetMap.

## Info in details message
### Info I (only in countries, [admin_level=2](http://wiki.openstreetmap.org/wiki/Tag:boundary%3Dadministrative#admin_level))
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/f9/6d/f96d8e4e63ac6047758d593c41b6af7d.png" width="20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/db/40/db40b90186e898fbad7384a0c1209b66.png" width="20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/46/2b/462b6ba35a4c91836ecbd49dec87a268.png" width="20"> - Shows the continent where the country is, in translated text from key [is_in:continent=*](http://wiki.openstreetmap.org/wiki/Key:is_in).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/0d/dd/0dddcfba0cc0b146b4d4daefa8b15f4b.png" width="20"> - Shows a link for Wikimedia Commons flag image. The key in OSM is [flag=*]().
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/ba/58/ba589601a3c6bd08b3dd24a6e01ca405.png" width="20"> - Shows the value for key [currency=*](http://wiki.openstreetmap.org/wiki/Key:currency).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/e2/ae/e2ae3fbb797cd0f6acd989012d88a311.png" width="20"> - Shows the value for key [timezone=*](http://wiki.openstreetmap.org/wiki/Key:timezone).


### Info II
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/4b/d4/4bd4eef2e016e0e731adfd4bce01e26a.png" width="20"> - Shows the value for the key [addr:full=*](http://wiki.openstreetmap.org/wiki/Key:addr).

### Info III
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/23/3d/233d517b860f0aa185da2aed93fbe1da.png" width="20"> - Shows the values for [addr:street, addr:housenumber, addr:housename, addr:city, addr:postcode, addr:district, addr:suburb, addr:province, addr:state and addr:country](http://wiki.openstreetmap.org/wiki/Key:addr) (in this order).

### Info IV
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/9c/ae/9caeec5f11cf26a686536f387877f2df.png" width="20"> - Shows the values for [ref=*](http://wiki.openstreetmap.org/wiki/Key:ref).

### Info V
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/0e/46/0e467e6540da67b516e4008b09e51e5e.png" width="20"> - Shows the value for keys [phone=*](http://wiki.openstreetmap.org/wiki/Key:phone) and [contact:phone=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/88/b7/88b7ff5231da0ed737b75431838e64cc.png" width="20"> - Shows the value for keys [phone=*](http://wiki.openstreetmap.org/wiki/Key:phone) and [contact:fax=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/4f/be/4fbe8b8445664253650cb40ccafb351b.png" width="20"> - Shows the value for keys [email=*](http://wiki.openstreetmap.org/wiki/Key:email) and [contact:email=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/db/40/db40b90186e898fbad7384a0c1209b66.png" width="20"> - Shows the value for keys [website=*](http://wiki.openstreetmap.org/wiki/Key:website) and [contact:website=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/9c/99/9c9962be511897c3b3ac524e69b58187.png" width="20"> - Shows the value for key [opening_hours=*](http://wiki.openstreetmap.org/wiki/Key:opening_hours).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/dd/a8/dda83c2f603a722724f7503f10e71f7e.png" width="20"> - Shows the value for key [internet_access=*](http://wiki.openstreetmap.org/wiki/Key:internet_access).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/dd/a8/dda83c2f603a722724f7503f10e71f7e.png" width="20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/3b/0e/3b0e2cd901fc112badc158ed4b9bff32.png" width="20"> - Shows the value for key [internet_access:fee=*](http://wiki.openstreetmap.org/wiki/Key:internet_access).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/a1/7e/a17e1add8fefd38df7260af6be51c040.png" width="20"> - Shows the data for key [stars=*](http://wiki.openstreetmap.org/wiki/Key:stars) with emojis: <img src="http://emojipedia-us.s3.amazonaws.com/cache/0c/56/0c566894a4885505b4653a49065d8e8c.png" width="20"> for stars and <img src="http://emojipedia-us.s3.amazonaws.com/cache/d7/1a/d71a0a0632199eacd815d249e0650ca9.png" width=20"> for superior classes.
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/2a/80/2a80a079191d67b5f01e8f19eb94942d.png" width="20"> - Shows the value for key [rooms=*](http://wiki.openstreetmap.org/wiki/Key:rooms).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/68/cf/68cfeb85990b3b70ec7ace2799c603b1.png" width="20"> - Shows the value for key [beds=*](http://wiki.openstreetmap.org/wiki/Key:beds).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/01/ad/01adc45a08e796991fc740bc8b576850.png" width="20"> - Shows the value for key [toilets=*](http://wiki.openstreetmap.org/wiki/Tag:amenity%3Dtoilets).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/c2/ac/c2acf72025e32c618ede65db686d2218.png" width="20"> - Shows the value for key [wheelchair=*](http://wiki.openstreetmap.org/wiki/Key:wheelchair).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/01/ad/01adc45a08e796991fc740bc8b576850.png" width="20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/c2/ac/c2acf72025e32c618ede65db686d2218.png" width="20"> - Shows the value for key [toilets:wheelchair](http://wiki.openstreetmap.org/wiki/Key:toilets:wheelchair).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/1c/e9/1ce945f364719c92f31d1d3a359a213f.png" width=20"> - Shows the value for key [dogs=*]().
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/28/fd/28fdb0f2484625057bf1fbb31e3d9c9a.png" width="20"> - Shows the value for key [smoking=*](http://wiki.openstreetmap.org/wiki/Key:smoking).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/cf/37/cf37721485841a80a9cdd4bf49116a7d.png" width=20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/6d/26/6d2636da3b9b216c228d5dee63741486.png" width="20"> - Shows the value for key [brand=*](http://wiki.openstreetmap.org/wiki/Key:brand).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/cf/37/cf37721485841a80a9cdd4bf49116a7d.png" width=20"> - Shows the value for key [operator=*](http://wiki.openstreetmap.org/wiki/Key:operator).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/a6/ef/a6effd2e68dfaa4e9ce8148f6a8a24a1.png" width="20"> - Shows the value for key [cuisine=*](http://wiki.openstreetmap.org/wiki/Key:cuisine).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/e5/86/e586a84c8349eb29bcfeff079d0fad32.png" width=20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/82/b9/82b9214edbc6d7ab5e6bee8cc640908f.png" width="20"> - Shows the value for key [clothes=*](http://wiki.openstreetmap.org/wiki/Key:clothes).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/97/71/9771e12ca6329e686113cf4d1495abe2.png" width="20"> - Shows the value for key [male:*](http://wiki.openstreetmap.org/wiki/Key:male).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/d1/59/d159e7b7a8f6f0a8328ce208db1f57d6.png" width="20"> - Shows the value for key [female=*](http://wiki.openstreetmap.org/wiki/Key:female).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/79/1c/791c910cca876b34dd0b87b856af5c94.png" width=20"> - Shows the value for key [unisex=*](http://wiki.openstreetmap.org/wiki/Key:unisex).

### Info VI
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/e8/e6/e8e63fbea8551ac533563f060b288cbc.png" width="20"> - Shows the data in keys [population=*](http://wiki.openstreetmap.org/wiki/Key:population) and [population:date=*](http://wiki.openstreetmap.org/wiki/Key:population).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/36/0c/360cc3327b81568eca02a5eea89f7d9b.png" width="20"><img src="http://emojipedia-us.s3.amazonaws.com/cache/bf/65/bf65142e3a417da50d3b0982a7d2b28c.png" width="20"> - Shows the value for key [ele=*](http://wiki.openstreetmap.org/wiki/Key:ele).

### Info VII
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/86/08/86083d6ab63531c44baaa4b07395ba20.png" width="20"> - Shows a link to Wikidata from the key [wikidata=*](http://wiki.openstreetmap.org/wiki/Wikidata).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/5a/99/5a9912fb595ff86142ce2bcd3df67c34.png" width="20"> - Shows a link to Wikipedia from the key [wikipedia=*](http://wiki.openstreetmap.org/wiki/Key:wikipedia).

## How it works
You can see the answer for this command in the file [details_message.md](https://github.com/Xevib/osmbot/blob/master/bot/templates/details_message.md) in the code. Templates are made with [Jinja2 (The Python Template Engine)](http://jinja.pocoo.org/), you can see how to use templates in [Template Designer Documentation](http://jinja.pocoo.org/docs/dev/templates/).