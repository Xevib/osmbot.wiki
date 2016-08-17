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
### Info I (only in countries, [admin_level=2](http://wiki.openstreetmap.org/wiki/Tag:boundary%3Dadministrative#admin_level) or [place=country](http://wiki.openstreetmap.org/wiki/Tag:place%3Dcountry))
* :earth_americas::earth_africa::earth_asia: - Shows the continent where the country is, in translated text from key [is_in:continent=*](http://wiki.openstreetmap.org/wiki/Key:is_in).
* :triangular_flag_on_post: - Shows a link for Wikimedia Commons flag image. The key in OSM is [flag=*]().
* :dollar: - Shows the value for key [currency=*](http://wiki.openstreetmap.org/wiki/Key:currency).
* :clock3::globe_with_meridians: - Shows the value for key [timezone=*](http://wiki.openstreetmap.org/wiki/Key:timezone).


### Info II
* :mailbox_with_mail: - Shows the value for the key [addr:full=*](http://wiki.openstreetmap.org/wiki/Key:addr).

### Info III
* :postbox: - Shows the values for [addr:street, addr:housenumber, addr:housename, addr:city, addr:postcode, addr:district, addr:suburb, addr:province, addr:state and addr:country](http://wiki.openstreetmap.org/wiki/Key:addr) (in this order).

### Info IV
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/9c/ae/9caeec5f11cf26a686536f387877f2df.png" width="20"> - Shows the values for [ref=*](http://wiki.openstreetmap.org/wiki/Key:ref).
* :oncoming_bus::heavy_division_sign::oncoming_automobile: - Shows the value for [lanes=*](http://wiki.openstreetmap.org/wiki/Key:lanes).
* :no_entry_sign: - Shows value for [maxspeed=*](http://wiki.openstreetmap.org/wiki/Key:maxspeed).
* :unlock: - Shows value for [access=*](http://wiki.openstreetmap.org/wiki/Key:access).
 * :unlock::walking: - Shows value for [foot=*](http://wiki.openstreetmap.org/wiki/Key:foot).
 * :unlock::racehorse: - Shows value for [horse=*](http://wiki.openstreetmap.org/wiki/Key:horse).
 * :unlock::bike: - Shows value for [bicycle=*](http://wiki.openstreetmap.org/wiki/Key:bicycle).
 * :unlock:<img src="http://emojipedia-us.s3.amazonaws.com/cache/c5/ca/c5caa83f029a1b4803504e2190bce6ec.png" width="20"> :car: :truck: :tractor: - Shows value for [motor_vehicle=*](http://wiki.openstreetmap.org/wiki/Key:motor_vehicle).
   * :unlock:<img src="http://emojipedia-us.s3.amazonaws.com/cache/c5/ca/c5caa83f029a1b4803504e2190bce6ec.png" width="20"> - Shows value for [motorcycle=*](http://wiki.openstreetmap.org/wiki/Key:motorcycle).
    * :unlock::car: - Shows value for [motorcar=*](http://wiki.openstreetmap.org/wiki/Key:motorcar).
    * :unlock::truck: - Shows value for [hgv=*](http://wiki.openstreetmap.org/wiki/Key:access#Land-based_transportation).
    * :unlock::tractor: - Shows value for [agricultural=*](http://wiki.openstreetmap.org/wiki/Key:agricultural).
 * :unlock::bus: - Shows value for [bus=*](http://wiki.openstreetmap.org/wiki/Key:psv).
 * :unlock::taxi: - Shows value for [taxi=*](http://wiki.openstreetmap.org/wiki/Key:psv).
 * :unlock::rotating_light: - Shows value for [emergency=*](http://wiki.openstreetmap.org/wiki/Key:access).

### Info V
* :telephone_receiver: - Shows the value for keys [phone=*](http://wiki.openstreetmap.org/wiki/Key:phone) and [contact:phone=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* :fax: - Shows the value for keys [phone=*](http://wiki.openstreetmap.org/wiki/Key:phone) and [contact:fax=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* :email: - Shows the value for keys [email=*](http://wiki.openstreetmap.org/wiki/Key:email) and [contact:email=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* :earth_africa: - Shows the value for keys [website=*](http://wiki.openstreetmap.org/wiki/Key:website) and [contact:website=*](http://wiki.openstreetmap.org/wiki/Key:contact).
* :clock330: - Shows the value for key [opening_hours=*](http://wiki.openstreetmap.org/wiki/Key:opening_hours).
* :signal_strength: - Shows the value for key [internet_access=*](http://wiki.openstreetmap.org/wiki/Key:internet_access).
* :signal_strength::money_with_wings: - Shows the value for key [internet_access:fee=*](http://wiki.openstreetmap.org/wiki/Key:internet_access).
* :eight_spoked_asterisk: - Shows the data for key [stars=*](http://wiki.openstreetmap.org/wiki/Key:stars) with emojis: :star: for stars and :heavy_plus_sign: for superior classes.
* :key: - Shows the value for key [rooms=*](http://wiki.openstreetmap.org/wiki/Key:rooms).
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/68/cf/68cfeb85990b3b70ec7ace2799c603b1.png" width="20"> - Shows the value for key [beds=*](http://wiki.openstreetmap.org/wiki/Key:beds).
* :wc: - Shows the value for key [toilets=*](http://wiki.openstreetmap.org/wiki/Tag:amenity%3Dtoilets).
* :wheelchair: - Shows the value for key [wheelchair=*](http://wiki.openstreetmap.org/wiki/Key:wheelchair).
* :wc::wheelchair: - Shows the value for key [toilets:wheelchair](http://wiki.openstreetmap.org/wiki/Key:toilets:wheelchair).
* :dog2: - Shows the value for key [dogs=*]().
* :smoking: - Shows the value for key [smoking=*](http://wiki.openstreetmap.org/wiki/Key:smoking).
* :briefcase::department_store: - Shows the value for key [brand=*](http://wiki.openstreetmap.org/wiki/Key:brand).
* :briefcase: - Shows the value for key [operator=*](http://wiki.openstreetmap.org/wiki/Key:operator).
* :egg: - Shows the value for key [cuisine=*](http://wiki.openstreetmap.org/wiki/Key:cuisine). Values with special emojis: _barbecue_ :fire:, _burger_ :hamburger:, _cake_ :cake:, _chicken_ :poultry_leg:, *coffee_shop* :coffee:, _curry_ :curry:, _donut_ :doughnut:, *fish_and_chips* :fish::fries:, *ice_cream* :ice_cream:, _gyros_ <img src="http://emojipedia-us.s3.amazonaws.com/cache/a9/a5/a9a524ae6d1d926749d9b8474ac238a2.png" width="20">, _kebab_ <img src="http://emojipedia-us.s3.amazonaws.com/cache/a9/a5/a9a524ae6d1d926749d9b8474ac238a2.png" width="20">, _pasta_ :spaghetti:, _pizza_ :pizza:, _sandwich_ <img src="http://emojipedia-us.s3.amazonaws.com/cache/52/60/5260c85742f897e6a33ec23e965d5445.png" width="20">, _sausage_ <img src="http://emojipedia-us.s3.amazonaws.com/cache/52/60/5260c85742f897e6a33ec23e965d5445.png" width="20">, _seafood_ :fish:<img src="http://emojipedia-us.s3.amazonaws.com/cache/9d/60/9d60310c5a51492632426ee23be858c1.png" width="20">, _soup_ :stew:, *steak_house* :meat_on_bone:, _sushi_ :sushi:, _tapas_ :fried_shrimp::beer:.  
* :necktie::womans_clothes: - Shows the value for key [clothes=*](http://wiki.openstreetmap.org/wiki/Key:clothes).
* :mens: - Shows the value for key [male:*](http://wiki.openstreetmap.org/wiki/Key:male).
* :womens: - Shows the value for key [female=*](http://wiki.openstreetmap.org/wiki/Key:female).
* :restroom: - Shows the value for key [unisex=*](http://wiki.openstreetmap.org/wiki/Key:unisex).

### Info VI
* <img src="http://emojipedia-us.s3.amazonaws.com/cache/e8/e6/e8e63fbea8551ac533563f060b288cbc.png" width="20"> - Shows the data in keys [population=*](http://wiki.openstreetmap.org/wiki/Key:population) and [population:date=*](http://wiki.openstreetmap.org/wiki/Key:population).
* :arrow_up_down::straight_ruler: - Shows the value for key [ele=*](http://wiki.openstreetmap.org/wiki/Key:ele).

### Info VII
* :green_book: - Shows a link to Wikidata from the key [wikidata=*](http://wiki.openstreetmap.org/wiki/Wikidata).
* :ledger: - Shows a link to Wikipedia from the key [wikipedia=*](http://wiki.openstreetmap.org/wiki/Key:wikipedia).

## Screenshots

## How it works
You can see the answer for this command in the file [details_message.md](https://github.com/Xevib/osmbot/blob/master/bot/templates/details_message.md) in the code. Templates are made with [Jinja2 (The Python Template Engine)](http://jinja.pocoo.org/), you can see how to use templates in [Template Designer Documentation](http://jinja.pocoo.org/docs/dev/templates/).
[Emoji Cheat Sheet](http://www.emoji-cheat-sheet.com/).