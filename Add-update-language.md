# Add/update a language

## How to (developers)

To add or update a new language you have to create a Pull request with:

1. The **messages.po** file downloaded from [Transifex](https://www.transifex.com/osm-catala/osmbot/) inside *bot/locales/language/LC_MESSAGES*.
2. The **messages.mo** file, to compile it execute on the directory *bot/locales/language/LC_MESSAGES*:
``` bash
msgfmt messages.po -o messages.mo
```
3. If the language is new create a entry for the language on the variable avaible_languages with the **language : language code** on https://github.com/Xevib/osmbot/blob/master/bot/osmbot_blueprint.py#L22