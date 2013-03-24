The file format specification below is currently just an overview. In depth explanations are given for some HunspellXML elements, but for information about what some of them do, you'll need to consult the [Hunspell documentation](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/) or Hunspell test and example files included in the [Hunspell-1.3.2.tar.gz file](http://sourceforge.net/projects/hunspell/files/Hunspell/1.3.2/).


# Top Level Elements
The root `<hunspell>...</hunspell>` element can contain the following elements:
* `<suppress ... />` **(optional)**
* `<metadata>...</metadata>` **(optional)**
* `<affixFile>... </affixFile>` **(required)**
* `<dictionaryFile>...</dictionaryFile>` **(required)**
* `<thesaurusFile>...</thesaurusFile>` **(optional)**
```
<hunspell>
	<suppress ... />
	<metadata> ... </metadata>
	<affixFile> ... </affixFile>
	<dictionaryFile> ... </dictionaryFile>
	<thesaurusFile> ... </thesaurusFile>
</hunspell>
```

# `<suppress.../>` **(optional)**
**Attributes:**
* blankLines=true|false
* myBlankLines=true|false
* comments=true|false
* myComments=true|false
* metadata=true|false

The suppress element allows you to hide metadata, comments, and blank lines from the final Hunspell affix file. You can enter comments inside the <affixFile> using <comment>...</comment>, but these can be hidden with myComments="true". You can enter blank lines with <br/>, but these can be hidden with myBlankLines="true".

# `<metadata>...</metadata>` **(optional)**
The elements inside metadata are used to create the plugins for LibreOffice, Firefox, and Opera. They can also affect the file name for the Hunspell .dic and .aff file. The `<metadata>` element and all its children are optional, but without it, the generated dictionary plugins will have no useful metadata. Example data is filled in below.

```
<metadata>
	<languageName>English</languageName>
	<localeList>en_US en_GB en_CA en</localeList>
	<filepath>mySubDirectory</filepath>
	<filename>myDicFilename</filename>
	<version>3.4</version>
	<license>Licensed under CC-BY-SA 3.0</license>
	<creator>Dr. R.G. English</creator>
	<contributors>
		<name>J.Q. Public</name>
		<name>John Smith III</name>
	</contributors>
	<dictionaryName>The Awesome English Dictionary, 3rd Edition</dictionaryName>
	<readme>Your really long ReadMe document can go here.</readme>
	<webpage>http://my.dictionary-website.com</webpage>
	<description>A long description of your dictionary goes here.</description>
	<shortDescription>A short description of your dictionary.</shortDescription>
	<firefoxVersion min="0.0" max="100.0" />
	<thunderbirdVersion min="0.0" max="100.0" />
</metadata>
```

## `<localeList>...</localeList>`

## `<filepath>...</filepath>`
If neither `<filename>` nor `<filepath>` is specified, the resulting Hunspell dictionary and plugins will be created in a directory with the same name as the `<languageCode>` value under `<settings>`, e.g. `en_US`. This directory will be in the same directory as the HunspellXML dictionary description file.

Otherwise, if `<filename>` is specified and not `<filepath>`, the Hunspell dictionary and plugins will be created in a directory with the same name as that specified in `<filename>`, which will be placed in the same director as the HunspellXML dictionary description file.

If `<filepath>` is specified, it may be either an absolute path, or a path relative to the location of the HunspellXML dictionary description file.

## `<filename>...</filename>`
If `<filename>` is not specified, the Hunspell dictionary files will be named based on the `<languageCode>` value under `<settings>`, e.g. `en_US`.

Otherwise, if `<filename>` is specified, the Hunspell dictionary will be named based on the value in `<filename>`. e.g. `<filename>my_awesome_dictionary</filename>` would result in my_awesome_dictionary.aff and my_awesome_dictionary.dic.

In the absence of a `<filepath>` value, `<filename>` will also determine the name of the directory the Hunspell files are placed in.


## `<firefoxVersion ... />`
**Attributes:**
* min=[version number]
* max=[version number]

## `<thunderbirdVersion ... />`
**Attributes:**
* min=[version number]
* max=[version number]

# `<affixFile>...</affixFile>` **(required)**
The `<affixFile>` element corresponds to the Hunspell .aff file. It contains information about:
* `<settings>` **(required)** - general settings
* `<affixes>` **(optional)** - affix rules (e.g. for noun and verb morphology)
* `<compounds>` **(optional)** - compound word formation rules
* `<suggestions>` **(optional)** - information to help the spell checker make suggestions for a misspelled word
* `<convert>` **(optional)** - data input and output conversions

```
...
<affixFile>
	<settings> ... </settings>
	<convert> ... </convert>
	<suggestions> ... </suggestions>
	<compounds> ... </compounds>
	<affixes> ... </affixes>
</affixFile>
...
```

## `<settings>...</settings>`

### `<languageCode>...</languageCode>`

## `<convert>...</convert>`

## `<suggestions>...</suggestions>`

## `<compounds>...</compounds>`

## `<affixes>...</affixes>`

### `<prefix>...</prefix> and <suffix>...</suffix>`
**Attributes:**
* flag
* combine=true|false

#### `<multiply><group>...</group></multiply>`

#### `<rule .../>`
**Attributes:**
* add=
* remove=
* where=
* combineFlags=
* morph=

#### `<tests>...</tests>`

##### `<good>Word List</good>`

##### `<bad>Word List</bad>`

# `<dictionaryFile>...</dictionaryFile>`

# `<thesaurusFile>...</thesaurusFile>`

# `<dictionaryFile>...</dictionaryFile>` **(optional)**

# `<thesaurusFile>...</thesaurusFile>` **(required)**