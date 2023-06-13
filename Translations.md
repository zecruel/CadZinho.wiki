Translations for CadZinho interface (localisation)

### Default language (English - UK):
![config2](https://user-images.githubusercontent.com/17029180/231559288-a8f9d746-d8fb-4cd8-aed6-781e3a81bb9d.png)

### Translation to Portuguese - Brazil:
![config3](https://user-images.githubusercontent.com/17029180/231559292-a6bcf16b-ce4f-4a2d-9531-c7bb5c1eab9c.png)

***

***

# How to create a translation


Create or edit .lua files in `lang` folder. Each file is specific for one variant language. The file name must be coded according POSIX convention (standards ISO 639-1 and ISO 3166-1 alpha-2), like lang_COUNTRY codes (eg. en_US.lua, pt_BR.lua, cz_CZ.lua). File contents is writen in Lua language and must be encoded in UTF8. See `pt_BR.lua` (Brazilian portuguese) example:

![language](https://user-images.githubusercontent.com/17029180/236826370-06b30959-9e3f-43e2-926a-1a63062798a4.png)



***

**NOTE**: For non latin-script languages (eg. cyrillic, japanese, chinese), you may need to change the interface font in `config.lua` file:

![fonts](https://user-images.githubusercontent.com/17029180/236827988-e5ade2a9-adbd-49b3-bf33-3b1f2743a7bb.png)

