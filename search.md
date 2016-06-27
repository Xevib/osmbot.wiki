# /search - Search in OSM

## Description

## How to use
### Simple search
You can type the command search with words to search (search term). It isn't necessary to type the first letter for places in capital letters:
```
/search new york
```
Returns results for «New York».

### Searches and languages
OpenStreetMap database is multingual, some places are tagged in more than one language. In this case, you can search in the language that you want. If you are searching for Slovenia country, you can type:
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
Yo get some results for «Central Park» in USA, UK and China. You can get better results typing:
```
/search central park, usa
```
Now, all the results are for United States of America. But you can get a better result typing:
```
/search central park, manhattan, usa
```

## Screenshots

## How it works
**Nominatim** is a search engine for OpenStreetMap data. The bot shows results from Nominatim search. You can see the page [«Nominatim» in OSM wiki](http://wiki.openstreetmap.org/wiki/Nominatim) (documentation) and can report problems with results in [this page](https://nominatim.openstreetmap.org) (button **«About&Help»** on right-top corner).

This is the same search system that uses the official OpenStreetMap webpage: www.openstreetmap.org .

Results show an emoji if the key=value for the result is defined in [typeemoji.py](https://github.com/Xevib/osmbot/blob/master/bot/typeemoji.py).