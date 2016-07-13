# Localization

## Set a language for OSMbot
Please see the [[/settings - Configure OSMbot|settings]] page on this wiki.

## How to add a new language
1. **Login in** [Transifex](https://www.transifex.com/) and type in box search «OSMbot», or follow this link to the page project: https://www.transifex.com/osm-catala/osmbot/ . 
2. **Request the language**: Select option «Languages» on left menu and then click the button «Request language».
3. **Select the language** in the list of available languages and click on «Request» button.

Now, team managers of project in Transifex will accept your request, and send you a invitation to join to the language translators team.

* **Begin the translation**: Go to «Languages» on left menu, select your language, click on «osmbot.pot» and then on «Translate» button. That's all.
* ![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/GHS-pictogram-exclam.svg/30px-GHS-pictogram-exclam.svg.png) **IMPORTANT:** You can translate words in **<** **>** like <**search_term**>. But it's very important don't translate commands: words that begin with **/**, like **/search**, **/map**, **/settings**, **/nearest**, etc.

* <img src="http://wiki.openstreetmap.org/w/images/f/f1/Request_languages.png" width="700">

* **Make a pull request** with new/updated language, see how to on [[«Add/update language»|Add-update-language]] (for developers). 

## Use of strings
* Strings for translate are used in the Telegram bot. You can see how they work in [«templates» directory](https://github.com/Xevib/osmbot/tree/master/bot/templates) on the code. One bot message can be created with two or more strings. One example [here](https://github.com/Xevib/osmbot/blob/master/bot/templates/send_location_message.md).
* The last four strings are used on StoreBot webpage: https://storebot.me/bot/osmbot . 

## State of translations
Languages with icon ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png), now are working on @OSMbot (last update: 7/11/16). You can view [languages that work now (in the code)](https://github.com/Xevib/osmbot/blob/master/bot/osmbot_blueprint.py#L22).

|Germanic languages|Romance languages|Slavic languages|Another languages|
|------------------|-----------------|----------------|-----------------|
|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - English ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png) **source**|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Asturian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Czech ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Chinese (HK) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|
|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Dutch ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Catalan ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Polish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Chinese (TW) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|
|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Swedish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Italian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Russian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Japanese ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|
|![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - German ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Spanish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Slovak ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Persian (IR) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png) _(fix RTL)_|
| |![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - French ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Ukrainian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Vietnamese ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|
| |![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - Galician ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)| |![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - Basque ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)|
| |![80%](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Progress_bar_80.svg/70px-Progress_bar_80.svg.png) - Portuguese (BR)| |![50%](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Progress_bar_50.svg/70px-Progress_bar_50.svg.png) - Hungarian|
| |![40%](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Progress_bar_40.svg/70px-Progress_bar_40.svg.png) - Portuguese| |![20%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Progress_bar_20.svg/70px-Progress_bar_20.svg.png) - Esperanto|

* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - English ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png) **source language**
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Asturian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Catalan ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Chinese (Hong Kong)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Chinese (Taiwan) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Czech ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Dutch ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Italian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Japanese ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Persian (Iran) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png) _(fixing RTL problems)_
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Polish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Russian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Spanish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Swedish ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Slovak ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Ukrainian ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - Vietnamese ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - Basque ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - French ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - Galician ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - German ![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Check_green_icon.svg/15px-Check_green_icon.svg.png)
* ![80%](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Progress_bar_80.svg/70px-Progress_bar_80.svg.png) - Portuguese (Brazil)
* ![50%](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Progress_bar_50.svg/70px-Progress_bar_50.svg.png) - Hungarian
* ![40%](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Progress_bar_40.svg/70px-Progress_bar_40.svg.png) - Portuguese
* ![20%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Progress_bar_20.svg/70px-Progress_bar_20.svg.png) - Esperanto
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) -  Arabic
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) -  Acoli
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Albanian
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Danish
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Finnish
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Greek
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Indonesian
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Korean
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Malayalam
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Spanish (Latin America)
* ![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - Uzbek

## Progress bars
![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png)
![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png)
![80%](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Progress_bar_80.svg/70px-Progress_bar_80.svg.png)
![70%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_70.svg/70px-Progress_bar_70.svg.png)
![60%](https://upload.wikimedia.org/wikipedia/commons/thumb/8/86/Progress_bar_60.svg/70px-Progress_bar_60.svg.png)
![50%](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Progress_bar_50.svg/70px-Progress_bar_50.svg.png)
![40%](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Progress_bar_40.svg/70px-Progress_bar_40.svg.png)
![30%](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2e/Progress_bar_30.svg/70px-Progress_bar_30.svg.png)
![20%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Progress_bar_20.svg/70px-Progress_bar_20.svg.png)
![10%](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c2/Progress_bar_10.svg/70px-Progress_bar_10.svg.png)
![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png)

