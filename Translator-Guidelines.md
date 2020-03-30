# Translator guidelines
These guidelines are supposed for people who wish to translate F&E to their own language.  
There are few **basic requirements** for F&E translations:
1. First, you should read [this article](https://www.renpy.org/doc/html/translation.html) in the RenPy documentation, as the translations are mainly based on the Ren'Py translation feature. Here you can acquire the basic knowledge about work with translation scripts.
2. The translation should be made by one, who really knows the language, without over relying on machine translators or dictionaries. The language should look natural like if Sayori were a real person.
3. The language main code should be taken from ISO 639-3 and the Unix code should be taken from the IETF specifications.
4. If the current game/mod fonts can't represent your language's writing, you can suggest your own fonts, but only if their license allows free using at least for non-commercial projects (commercial usage allowance is highly recommended as possible donations may be interpreted as a commerce).
5. Translating should be done on a clone of the mod repository, not even the last released version. It contains the last unreleased changes and the activated developer flag.
6. Be ready to maintain your translations in the future, as every new version brings a bundle of new lines or line amends.
## How to create a new translation
1. Go to "Generate Translations" in the Ren'Py Launcher
2. Enter your language's main code (see requirement #3). We recommend also to remove the flag "Generate empty strings for translations", as it will cause less problems for incomplete translations.
3. Go to `/game/tl/<your_lang_code>`. Here will be translation files to edit.
4. Open `game/greetings.rpy` and make a copy of the topic `s_greeting_3_eng` for your language and name it `s_gretting_3_<main code>`
5. Open `game/poems.rpy` and add values `title['<main code>']` and `test['<main code>']` with translations for each poem to their objects.
6. Send your translated files & fonts to AlexanDDOS on his Reddit (`u/AlexanDDOS`) or E-Mail (`alexanDDOS@mail.ru`)
## How can I test out my translation
*This section requires the basic knowledge of Python coding. If you doesn't have it, be sure to ask a project coder for some help*  
1. First you need to create a `GameLang` class implementation in the `lang_dict` global object. It represents your translation for some mod mechanics. Open `game/langs.rpy` and before the `cur_lang` definition add this line:  
`    lang_dict[<main code>] = GameLang(<main code>, _(<language name in English>), <unicode mode>, (<tuple of possible Sayori name's writing in your language>), <Unix code>, True)`
2. Include the needed fonts in `translate <main code> python` and `translate <main code> style <edited style name>` blocks in `game/tl/<main code>/common.rpy`.
## Special variables for translations
`gender` - player's gender. Possible values: `None` - not stated, `True` - female, `False` - male