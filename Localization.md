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
Languages with icon :heavy_check_mark: , now are working on @OSMbot (last update: 11/17/16). You can view [languages that work now (in the code)](https://github.com/Xevib/osmbot/blob/master/bot/osmbot.py#L28).

|[Germanic](https://en.wikipedia.org/wiki/Germanic_languages)|[Romance](https://en.wikipedia.org/wiki/Romance_languages)|[Slavic](https://en.wikipedia.org/wiki/Slavic_languages)|Other|
|------------------|-----------------|----------------|-----------------|
|:keycap_ten: English:wrench: :heavy_check_mark:|:nine: Asturian :heavy_check_mark:|:keycap_ten: Czech :heavy_check_mark:|:keycap_ten: Chinese (CN) :heavy_check_mark:|
|:nine: Dutch :heavy_check_mark:|:keycap_ten: Catalan :heavy_check_mark:|:keycap_ten: Polish :heavy_check_mark:|:keycap_ten: Chinese (HK) :heavy_check_mark:|
|:keycap_ten: Swedish :heavy_check_mark:|:keycap_ten: Cat. (Valencian) :heavy_check_mark:|:keycap_ten: Russian :heavy_check_mark:|:keycap_ten: Chinese (TW) :heavy_check_mark:|
|:nine: German :heavy_check_mark:|:keycap_ten: Italian :heavy_check_mark:|:keycap_ten: Slovak :heavy_check_mark:|:keycap_ten: Hungarian :heavy_check_mark:|
|:zero: Danish|:keycap_ten: Portuguese :heavy_check_mark:|:keycap_ten: Ukrainian :heavy_check_mark:|:nine: Japanese :heavy_check_mark:|
| |:keycap_ten: Spanish :heavy_check_mark:| |:keycap_ten: Persian (IR):bangbang::arrow_left:  :heavy_check_mark:|
| |:nine: French :heavy_check_mark:| |:nine: Vietnamese :heavy_check_mark:|
| |:keycap_ten: Galician :heavy_check_mark:| |:eight: Basque :heavy_check_mark: |
| |:eight: Portuguese (BR)| |:two: Kannada|
| |:zero: Spanish (LA)| |:two: Esperanto|
| | | |:zero: Arabic :arrow_left: |
| | | |:zero: Acoli|
| | | |:zero: Albanian|
| | | |:zero: Finnish|
| | | |:zero: Greek|
| | | |:zero: Indonesian|
| | | |:zero: Khmer|
| | | |:zero: Korean|
| | | |:zero: Malayalam|
| | | |:zero: Tamil|
| | | |:zero: Uzbek|

## Legend for languages table

* :wrench: : **source language**
* :heavy_check_mark: : languages working on OSMbot
* :arrow_left: : RTL languages
* :bangbang: : _Fixing RTL problems_

### Progress bars
|Greater than 80%<br><blockquote>Can be added<br>on OSMbot</blockquote>|40-80%<br><blockquote>In progress,<br>need work</blockquote>|Less than 40%<br><blockquote>Can be removed<br>from Transifex</blockquote>|
|----|----|----|
|![100%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_100.svg/70px-Progress_bar_100.svg.png) - :keycap_ten:|![70%](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Progress_bar_70.svg/70px-Progress_bar_70.svg.png) - :seven:|![30%](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2e/Progress_bar_30.svg/70px-Progress_bar_30.svg.png) - :three:|
|![90%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Progress_bar_90.svg/70px-Progress_bar_90.svg.png) - :nine:|![60%](https://upload.wikimedia.org/wikipedia/commons/thumb/8/86/Progress_bar_60.svg/70px-Progress_bar_60.svg.png) - :six:|![20%](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Progress_bar_20.svg/70px-Progress_bar_20.svg.png) - :two:|
|![80%](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Progress_bar_80.svg/70px-Progress_bar_80.svg.png) - :eight:|![50%](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Progress_bar_50.svg/70px-Progress_bar_50.svg.png) - :five:|![10%](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c2/Progress_bar_10.svg/70px-Progress_bar_10.svg.png) - :one:|
||![40%](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Progress_bar_40.svg/70px-Progress_bar_40.svg.png) - :four:|![0%](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Progress_bar_0.svg/70px-Progress_bar_0.svg.png) - :zero:|
 
## How we fix RTL problems in code
* List of RTL languages in this line: https://github.com/Xevib/osmbot/blob/master/bot/osmbot.py#L37
* Variable that defines if language is RTL: https://github.com/Xevib/osmbot/blob/master/bot/osmbot.py#L635
* We add ```{% if is_rtl -%}{{'\U0000200F'}}{% endif -%}``` before lines, you can see an example [here](https://github.com/Xevib/osmbot/pull/131/commits/3bd1c49d03af343aaa6f9539be5600de8a17d07e).
* Some strings in RTL need to change its direction to LTR. In this case we use ```{% if is_rtl -%}{{'\U0000200E'}}{% endif -%}```, you can see an example [here](https://github.com/Xevib/osmbot/blob/master/bot/templates/phone_message.md): first get right-alignment and then force phone to get LTR direction. 
* ```\U0000200F``` is the [Right-to-left mark](https://en.wikipedia.org/wiki/Right-to-left_mark) that refers to [this Unicode character](http://www.fileformat.info/info/unicode/char/200f/index.htm) that forces RTL direction in strings. You can see more info on [«How to use Unicode controls for bidi text»](https://www.w3.org/International/questions/qa-bidi-unicode-controls).
* RTL languages are marked with :arrow_left: on the table.