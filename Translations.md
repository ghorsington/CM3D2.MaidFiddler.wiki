Maid Fiddler is built with extensive localisation in mind -- one of the features that supports this is the ability to translate the tool easily.

As of right now, only a few languages are available, but hopefully the choice will be expanded in the near future.

## How to get translations
The latest 'official' translations can be found in the [Resources folder](https://github.com/denikson/CM3D2.MaidFiddler/tree/master/Resources/Translations) in the master repository.

### Currently available translations

| Language | Language (English name) | Version | Supported Maid Fiddler version| Author(s) |
| ----------- | -------------------- | ------- | --------- | ---- |
| [English](https://raw.githubusercontent.com/denikson/CM3D2.MaidFiddler/master/Resources/Translations/ENG.txt) | English | 1.26-4 |BETA 0.9a | Denikson, Algester, CM3D2 Translation Team |
| [日本語](https://raw.githubusercontent.com/denikson/CM3D2.MaidFiddler/master/Resources/Translations/JPN.txt) | Japanese | 1.26 |BETA 0.8d| anon (shared by **syamiria** on HongFire), edited by Denikson |
| [日本語](http://ux.getuploader.com/cm3d2_f/download/220/cm3d2_f_220.zip) | Japanese | 0.9d |BETA 0.9b| 暇人 (A man of leisure) |
| [简体中文](https://raw.githubusercontent.com/denikson/CM3D2.MaidFiddler/master/Resources/Translations/CHS.txt) | Simplified Chinese | 1.32 |BETA 0.9c| kumo31 (edited by CaiMiao) |


## How to install
1. Select and download the translation file.
2. Move the file to `UnityInjector\Config\MaidFiddler\Translations`.
3. Open CM3D2 and open Maid Fiddler.
4. Go to `Other > Language` (last toolbar tab, first option).
5. Select the installed language and press `Apply`.


*For Beta 0.7 and older versions:* Rename the downloaded file to `labels.txt` and place it into `UnityInjector\Config\MaidFiddler`.

## How to translate and contribute
Feel like translating? Download the [English translation](https://raw.githubusercontent.com/denikson/CM3D2.MaidFiddler/master/Resources/Translations/ENG.txt) (or any other one found in the [Resources folder](https://github.com/denikson/CM3D2.MaidFiddler/tree/master/Resources/Translations)) and use it as a template to make your own translation.

Consider also contributing to the development of Maid Fiddler by providing your translation to the public! Just contact **denikson** either on [HongFire by PM](http://www.hongfire.com/forum/private.php?do=newpm&u=1347954), GitHub by making pull requests or any other mean of communication!

### Upgrading translation files to Beta 0.8
Since Beta 0.8, Maid Fiddler allows to load multiple translation files. To make the translation file compatible with Maid Fiddler Beta 0.8+, do the following:

#### 1. Add description tag
At the beginning of the translation file, add the following line

```
#MAIDFIDDLER_TRANSLATION "<Language>" "<Version>" "<Authors>"
```

Replace `<Language>` with the language name (e.g. English, Русскии́ or 中文), `<Version>` with the translation file version, and `<Authors>` with the name(s) of the author(s). If you don't need a certain value, simply leave it empty by writing `""`.

#### 2. Name the translation file appropriately
Finally, name the text file appropriately. The translation file must always be a `.txt` file, but the name of the file itself can be chosen freely. However, it is highly suggested to use a 3-letter language code as the name. Most of the well-known language codes are defined in the [ISO 639-3](https://en.wikipedia.org/wiki/ISO_639-3) standard, and even more codes can be found in the [ISO 639-6](https://en.wikipedia.org/wiki/ISO_639-6) standard.

The list of ISO 639-3 codes can be found on [Wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-3_codes).
