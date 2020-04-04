These guidelines are supposed for people who want to translate F&E into their own language or claim their ready translation as official.  
There are few **basic requirements** for F&E translations:
1. First, you should read this and [this](https://www.renpy.org/doc/html/translation.html) articles. Here you can acquire the basic knowledge about work with translation scripts and the specifications related certainly to F&E. The translation must be made with the translating feature of Ren'Py. Translations that's made with unnecessary changes in the game or mod files are rejected. 
2. The translation should be made by one, who really knows the language, without over relying on machine translators or dictionaries. The language should look natural like if Sayori were a real person.
3. The language main code should be taken from ISO 639-3 and the Unix code should be taken from the IETF specifications.
4. If the current game/mod fonts can't represent your language's writing, you can suggest your own fonts, but only if their license allows free using at least for non-commercial projects (commercial usage allowance is highly recommended as possible donations may be interpreted as a commerce). The unrelated mod authors don't take responsibility for wrong licensing, but are ready to replace all the pirated fonts ASAP.
5. Translating should be done on a clone of the mod repository, not even the last released version. It contains the last unreleased changes and the activated developer flag.
6. Be ready to maintain your translations in the future, as every new version brings a bundle of new lines or line amends.
7. The translation scripts **may not contain the Tab character** or Ren'Py will reject this script and the game will crash. Set your text editor to use 4 spaces instead of Tab or enter them manually whenever you need to make an indent. 
8. All the translation assets (new fonts, translated sprites and sounds, etc.) should be placed inside `game/mod_assets` and `game/tl/<main_code>/mod_assets` directories or their sub-directories and can't directly replace any of the existing game or mod files.
9. Respect the others' job. Mention **all the people** who worked on your translation. Their & your names will be added to the credits right after your translation is approved. If your team has a name, be proud to mention it as well. We don't accept help from leaders who don't respect their team's job.
# How to create a new translation
1. Go to "Generate Translations" in the Ren'Py Launcher
2. Enter your language's main code (see requirement #3). We recommend also to remove the flag "Generate empty strings for translations", as it will cause less problems for incomplete translations.
3. Go to `/game/tl/<your_lang_code>`. Here will be translation files to edit.
4. Open `game/greetings.rpy` and make a copy of the topic `s_greeting_3_eng` for your language and name it `s_gretting_3_<main code>`
5. Open `game/poems.rpy` and add values `title['<main code>']` and `test['<main code>']` with translations for each poem to their objects.
6. Send your translated files & fonts to AlexanDDOS (the chief developer) on his Reddit (`u/AlexanDDOS`) or E-Mail (`alexanDDOS@mail.ru`). You can also pull the scripts or changes in them to the GitHub repo, but you should notice if you need a coder's help to complete the integration or mark your translation as incomplete (unavailable for non-developing users even in released versions until you finish it).
# How can I test out my translation
*This section requires the basic knowledge of Python coding. If you doesn't have it, be sure to ask a project coder for some help*  
1. First you need to create a `GameLang` class implementation in the `lang_dict` global object. It represents your translation for some mod mechanics. Open `game/langs.rpy` and before the `cur_lang` definition add this line:  
`    lang_dict[<main code>] = GameLang(<main code>, _(<language name in English>), <unicode mode>, (<tuple of possible Sayori name's writing in your language>), <Unix code>, True)`
2. Include the needed fonts in `translate <main code> python` and `translate <main code> style <edited style name>` blocks in `game/tl/<main code>/common.rpy`.
# Special variables for translations
`gender` - player's gender. Possible values: `None` - not stated, `True` - female, `False` - male  
`s_name` - Sayori's name. Use it instead of direct mentions of her name if may have few variants (see below).  
You can also define your oven variables or override the existing ones inside `translate` blocks. Be sure you have placed `$` characters before lines with Python commands and your definitions don't conflict with any of non-translation mechanics. 
# What if Sayori's name is controversial in my language?
You should notice the coders if your language has any controversies in spelling Sayori's name, since the mod supports changing the spelling as an option, and suggest all the possible variants of the spelling.  
This feature comes from the first versions of F&E that had Russian, a language with such controversies. You can use its definition string in `langs.rpy` as an example of a language using this 'multi-naming' system. Pay your attention also on `s_name_list`. It is the list of **all the possible** variants of Sayori's name in all the languages, including the **variants that are possible due to technical limitations or allowed replacements** (*e.g. `Саёри` in Russian my be represented as `Саери`, because it's allowed by the spelling rules, though the latter variant isn't mentioned in the name alternatives*). All the variants in this list should be in the **lowercase**.