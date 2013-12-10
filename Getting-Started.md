UNDER CONSTRUCTION

# Minimal HunspellXML File
This is the minimal valid HunspellXML file. If you leave any of these elements out, the file won't validate. 
```
<hunspell>
	<affixFile>
		<settings>
			<languageCode>ebo_CG</languageCode>
			<characterSet>UTF-8</characterSet>
			<flagType>long</flagType>
		</settings>
	</affixFile>
	

	<dictionaryFile>
	</dictionaryFile>
</hunspell>
```

* You should change the language and country code values in `<languageCode>...</languageCode>` to match your language and country.
* You can change the value in `<characterSet>...</characterSet>` but "UTF-8" is the recommended value. (See info about [`<characterSet>[option]</characterSet>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#charactersetoptioncharacterset-required).)
* You can change the value in `<flagType>...</flagType>` but "long" is the recommended value. (See [`<flagType>[option]</flagType>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#flagtypeoptionflagtype-required).)