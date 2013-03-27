The file format specification below is currently just an overview. In depth explanations are given for some HunspellXML elements, but for information about what some of them do, you'll need to consult the [Hunspell documentation](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/) or Hunspell test and example files included in the [Hunspell-1.3.2.tar.gz file](http://sourceforge.net/projects/hunspell/files/Hunspell/1.3.2/).

# Conventions
The following conventions are used in describing the data format of the XML elements:
* [text] - any sequence of text
* [integer] - an integer value
* [integer:0-99] - an integer value with a minimum possible value of 0 and a maximum possible value of 99
* [boolean] - a boolean variable with possible values of either "true" or "false"
* [char] - a single character
* [list of chars] - a list of characters separated by spaces
* [flag] - the format of the flag datatype varies depending on what is set in the `<flagType>` element in the `<settings>` block
* [list of flags] - a list of flags, separated by spaces
* [locale] - a locale is an [ISO639-1](http://en.wikipedia.org/wiki/ISO_639-1), [ISO639-2](http://en.wikipedia.org/wiki/ISO_639-2), or [ISO639-3](http://en.wikipedia.org/wiki/ISO_639-3) language code, optionally followed by an underscore and an [ISO3166-1 alpha-2 country code](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). (examples: en_US, ebo_CG, en, ebo)
* [list of locales] - a list of locales, separated by spaces
* [regex] - a simplied regular expression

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
* blankLines [boolean]
* myBlankLines [boolean]
* comments [boolean]
* myComments [boolean]
* metadata [boolean]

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

## `<localeList>[list of locales]</localeList>`
The `<localeList>` element contains a list of language codes (with their country codes). Each language code should be separated from the next by a space. The last item in the list can be a language code without a country code.

If the <languageCode> element under `<settings>` contains a bare language code with no country code, then you need to specify a  language code + country code combination in `<localeList>` under `<metadata>`, otherwise the plugin for LibreOffice and will not function properly.

## `<filepath>[path to output file]</filepath>`
If neither `<filename>` nor `<filepath>` is specified, the resulting Hunspell dictionary and plugins will be created in a directory with the same name as the `<languageCode>` value under `<settings>`, e.g. `en_US`. This directory will be in the same directory as the HunspellXML dictionary description file.

Otherwise, if `<filename>` is specified and not `<filepath>`, the Hunspell dictionary and plugins will be created in a directory with the same name as that specified in `<filename>`, which will be placed in the same director as the HunspellXML dictionary description file.

If `<filepath>` is specified, it may be either an absolute path, or a path relative to the location of the HunspellXML dictionary description file.

## `<filename>[output filename base]</filename>`
If `<filename>` is not specified, the Hunspell dictionary files will be named based on the `<languageCode>` value under `<settings>`, e.g. `en_US`.

Otherwise, if `<filename>` is specified, the Hunspell dictionary will be named based on the value in `<filename>`. e.g. `<filename>my_awesome_dictionary</filename>` would result in my_awesome_dictionary.aff and my_awesome_dictionary.dic.

In the absence of a `<filepath>` value, `<filename>` will also determine the name of the directory the Hunspell files are placed in.


## `<firefoxVersion ... />`
**Attributes:**
* min [text] - the maximum version number this plugin is compatible with
* max [text] - the maximum version number this plugin is compatible with

All Firefox plugins require the creator to specify the minimum and maximum versions of Firefox/Thunderbird that the plugin will work with. You can specify these values using the `<firefoxVersion>` element. Otherwise, the plugin will be given default values of 0.0 minimum and 100.0 maximum.

## `<thunderbirdVersion ... />`
**Attributes:**
* min [text] - the maximum version number this plugin is compatible with
* max [text] - the maximum version number this plugin is compatible with

All Thunderbird plugins require the creator to specify the minimum and maximum versions of Firefox/Thunderbird that the plugin will work with. You can specify these values using the `<thunderbirdVersion>` element. Otherwise, the plugin will be given default values of 0.0 minimum and 100.0 maximum.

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
The settings element contains general settings that affect the Hunspell dictionary. `<languageCode>`, `<characterSet>` and `<flagType>` are required in HunspellXML.

```
<settings>
	<languageCode>xxx_XX</languageCode>
	<characterSet>UTF-8</characterSet>
	<flagType>long</flagType>
	<wordChars>- ' _</wordChars>
	<ignore>- ' _</ignore>
	<circumfix flag="CF"/>
	<forbiddenWord flag="FW"/>
	<keepCase flag="KC"/>
	<needAffix flag="NA"/>
	<substandard flag="ss"/>
	<checkSharpS flag="SS"/>
	<complexPrefixes/>
	<fullStrip/>
</settings>
```

### `<languageCode>[locale]</languageCode>` **(required)**
The `<languageCode>` element must contain the 2- or 3-letter language code for your language, followed optionally by an underscore and the 2-letter country code. 

**Note:** If you do not specify a country code here, you will need to specify a country code in the `<localeList>` element in `<metadata>`, otherwise the LibreOffice plugin will not function properly.

### `<characterSet>[option]</characterSet>` **(required)**
You are encouraged to use the `<characterSet>` value of "UTF-8", and to encode all of your input files in UTF-8.

However, the following character sets are also available for use:
UTF-8, ISO8859-1, ISO8859-2, ISO8859-3, ISO8859-4, ISO8859-5, ISO8859-6, ISO8859-7, ISO8859-8, ISO8859-9, ISO8859−10, ISO8859−13, ISO8859−14, ISO8859−15, KOI8-R, KOI8-U, microsoft-cp1251, ISCII-DEVANAGARI

One of these codes must be specified, and all your input data (including the HunspellXML file!) must be in this encoding for your dictionary to be properly created.

### `<flagType>[option]</flagType>` **(required)**
Hunspell uses "flags" to specify what kinds of affixes can attach to dictionary words to add morphemes to them. Each morphology rule has a flag associated with it, and words in the dictionary may also have flags, indicating which morphology rules can attach to them.

For example, an English verb like "jump" might have affix flags "ED", "-S", and "IG", corresponding to the morphology rules for adding the morphemes "-ed" (past tense), "-s" (3rd person present tense) and "-ing (present participle).

All flags in the Hunspell affix rules and in the dictionary must have the same form, but there are 4 different options. I recommend using either the "short" or "long" flag types, but here are all 4 options:
* short - 1-character ASCII codes, e.g. A B s x ! (recommended)
* long - 2-character ASCII codes, e.g. AF PF ED -S dv (recommended)
* num - integer number codes between 1 and 65000, e.g. 1 2 4 129 65000
* UTF-8 - 1-character Unicode code (not currently recommended)

### `<wordChars>[list of chars]</wordChars>`
This element can contain a list of single characters that are considered as part of a word. For example, - (dash) and ' (apostrophe). Each character should be just a single letter separated from the others by a space.

`<wordChars>- '</wordChars>`

**Hunspell documentation:**
> WORDCHARS extends tokenizer of Hunspell command line interface with additional word character. For example, dot, dash, n-dash, numbers, percent sign are word character in Hungarian.

### `<ignore>[list of chars]</ignore>`
This element can contain a list of characters that should be ignored in dictionary words. Each character should be just a single letter, and separated from the others by a space.

`<ignore>a e i o u</ignore>`

**Hunspell documentation:**
> Ignore characters from dictionary words, affixes and input words. Useful for optional characters, as Arabic diacritical marks (Harakat) or Hebrew niqqud.

### Settings that require a flag attribute
The following setting elements require a "flag" attribute. Consult the Hunspell documentation for more about how and when to use them.

* `<checkSharpS flag="[flag]"/>`
* `<circumfix flag="[flag]"/>`
* `<forbiddenWord flag="[flag]"/>`
* `<keepCase flag="[flag]"/>`
* `<needAffix flag="[flag]"/>`
* `<substandard flag="[flag]"/>`

### `<checkSharpS flag="[flag]"/>`
**Hunspell documentation:**
> SS letter pair in uppercased (German) words may be upper case sharp s (ß). Hunspell can handle this special casing with the CHECKSHARPS declaration (see also KEEPCASE flag and tests/germancompounding example) in both spelling and suggestion.

### `<circumfix flag="[flag]"/>`
**Hunspell documentation:**
> Affixes signed with CIRCUMFIX flag may be on a word when this word also has a prefix with CIRCUMFIX flag and vice versa.

### `<forbiddenWord flag="[flag]"/>`
**Hunspell documentation:**
> This flag signs forbidden word form. Because affixed forms are also forbidden, we can subtract a subset from set of the accepted affixed and compound words.

### `<keepCase flag="[flag]"/>`
**Hunspell documentation:**
> Forbid uppercased and capitalized forms of words signed with KEEPCASE flags. Useful for special orthographies (measurements and currency often keep their case in uppercased texts) and writing systems (e.g. keeping lower case of IPA characters).
> Note: With CHECKSHARPS declaration, words with sharp s and KEEPCASE flag may be capitalized and uppercased, but uppercased forms of these words may not contain sharp s, only SS. See germancompounding example in the tests directory of the Hunspell distribution.
> Note: Using lot of zero affixes may have a big cost, because every zero affix is checked under affix
analysis before the other affixes.

### `<needAffix flag="[flag]"/>`
**Hunspell documentation:**
> This flag signs virtual stems in the dictionary. Only affixed forms of these words will be accepted by Hunspell. Except, if the dictionary word has a homonym or a zero affix. NEEDAFFIX works also with prefixes and prefix + suffix combinations (see tests/pseudoroot5.*).

### `<substandard flag="[flag]"/>`
**Hunspell documentation:**
> SUBSTANDARD flag signs affix rules and dictionary words (allomorphs) not used in morphological generation (and in suggestion in the future versions). See also NOSUGGEST.

### Settings that require only an empty element
The following elements do not require any attributes or text. They are empty elements that, by their presence, turn on a feature. Consult the Hunspell documentation for more about how and when to use them.
* <complexPrefixes/> (Enables 2 prefixes and 1 suffix, instead of the normal 1 prefix and 2 suffixes)
* <fullStrip/>

### `<complexPrefixes/>`
By default, Hunspell allows a chain of 3 affix rules: 2 suffixes and 1 prefix. However, if the `<complexPrefixes/>` setting is used, Hunspell will allow 2 prefixes and 1 suffix instead. You may want to change this setting if your language has more prefix slots than suffix slots.

### `<fullStrip/>`
**Hunspell documentation:**
> With FULLSTRIP ,affixrules can strip full words, not only one less characters.
> Note: conditions may be word length without FULLSTRIP ,too.

## `<convert>...</convert>`
Hunspell allows you to specify input and output conversion tables. (See the Hunspell documentation and test files for ICONV and OCONV). These conversion tables are placed inside the `<convert>` element in HunspellXML.

```
<convert>
	<input from="ş" to="ș"/>
	<input from="ţ" to="ț"/>
	<input from="Ş" to="Ș"/>
	<input from="Ţ" to="Ț"/>

	<output to="ş" from="ș"/>
	<output to="ţ" from="ț"/>
	<output to="Ş" from="Ș"/>
	<output to="Ţ" from="Ț"/>
</convert>
```

## `<suggestions>...</suggestions>`

```
<suggestions>
	<tryChars capitalize="[boolean]">[list of chars]</tryChars>
	<keyboard>...</keyboard>
	<phone>...</phone>
	<replacements>...</replacements>
	<mappings>...</mappings>
	<noSuggestions flag="[flag]"/>
	<warn flag="[flag]"/>
	<forbidWarn/>
	<maxCompoundSuggestions>[integer]</maxCompoundSuggestions>
	<maxNGramSuggestions>[integer]</maxNGramSuggestions>
	<maxDifference>[integer:0-10]</maxDifference>
	<onlyMaxDifference/>
	<noSplitSuggestions/>
	<suggestionsWithDots/>
</suggestions>
```

### `<tryChars>[list of chars]</tryChars>`
**Attributes:**
* capitalize [boolean] (optional)

These are the characters that Hunspell should use to try to find correctly spelled words that are only one letter different from the misspelled word. Put them in the order of frequency, if possible. Use the capitalize="true" attribute to specify letters in just lowercase and have the uppercase letters added as well. Each item in the list should be only one character in length, separated by spaces.

### `<keyboard>[text]</keyboard>`
**Attributes:**
* layout [QWERTY|AZERTY|Dvorak] (optional)

Specify a list of neighboring keys on the keyboard. Non-neighbors are separated from each other by a vertical line.
**Hunspell documentation:**
> Hunspell searches and suggests words with one different character replaced by a neighbor KEY character. Not neighbor characters in KEY string separated by vertical line characters. Suggested KEY parameters for QWERTY and Dvorak keyboard layouts:
> KEY qwertyuiop|asdfghjkl|zxcvbnm
> KEY pyfgcrl|aeouidhtns|qjkxbmwvz
> Using the first QWERTY layout, Hunspell suggests "nude" and "node" for "*nide". A character may have more neighbors, too:
> KEY qwertzuop|yxcvbnm|qaw|say|wse|dsx|sy|edr|fdc|dx|rft|gfv|fc|tgz|hgb|gv|zhu|jhn|hb|uji|kjm|jn|iko|lkm

Example:
`<keyboard>qwertyuiop|asdfghjkl|zxcvbnm</keyboard>`

You can also use one of the prebuilt keyboard layouts by specifying the layout attribute:
* QWERTY
* AZERTY
* Dvorak

`<keyboard layout="QWERTY"/>`

### `<phone>...</phone>

**Hunspell documentation:**
> PHONE uses a table-driven phonetic transcription algorithm borrowed from Aspell. It is useful for languages with not pronunciation based orthography. You can add a full alphabet conversion and other rules for conversion of special letter sequences. For detailed documentation see http://aspell.net/man-html/Phonetic-Code.html. **Note:** Multibyte UTF-8 characters have not worked with bracket expression yet. Dash expression has signed bytes and not UTF-8 characters yet.

In HunspellXML, the `<phone>...</phone>` element should contain a set of `<rule>[text]</rule>` elements. Each rule should contain a phone rule formatted according to the [ASpell rules](http://aspell.net/man-html/Phonetic-Code.html).

Here are a couple of rules for English from the Hunspell tests/phone.aff file:
```
<phone>
	<rule>ER(AEIOUY)-^ *R </rule>
	<rule>GH(AEIOUY)-  K </rule>
</phone>
```

### `<replacements>...</replacements>`

In HunspellXML, the `<replacements>...</replacements>` element should contain a set of `<replace .../>` elements.

#### `<replace .../>`
**Attributes:**
* from [text] - the character(s) to replace
* to [text] - what to replace them with
* reverse [boolean] (optional) - whether the reverse rule should be generated automatically

**Hunspell documentation:**
> With this table, Hunspell can suggest the right forms for the typical faults of spelling when the incorrect form differs by more, than 1 letter from the right form. The search string supports the regex boundary signs (ˆ and $). For example a possible English replacement table definition to handle misspelled consonants:

```
<replacements>
	<replace from="f" to="ph" reverse="true"/>
	<replace from="tion$" to="shun"/>
	<replace from="^cooccurr" to="co-occur"/>
	<replace from="^alot$" to="a_lot"/>
</replacements >
```

**Notes:**
* You can use underscore _ in the "to" attribute to suggest words separated by a space.
* The reverse="true" attribute allows a shorthand., i.e. the following two examples are equivalent:

```
<replacements>
	<replace from="f" to="ph"/> (multiple)
	<replace from="ph" to="f"/> (multiple)
</replacements>
```

```
<replacements>
	<replace from="f" to="ph" reverse="true"/>
</replacements>
```

### `<mappings>...</ mappings>`
**Hunspell documentation:**
> We can define language-dependent information on characters and character sequences that should be considered related (i.e. nearer than other chars not in the set) in the affix file (.aff) by a map table. With this table, Hunspell can suggest the right forms for words, which incorrectly choose the wrong letter or letter groups from a related set more than once in a word.

See `<replacements>`.

In HunspellXML, the `<mappings>...</mappings>` element should contain a set of `<map>[text]</map>` elements. Each `<map>[text]</map>` should contain a list of characters or characters sequences. Each character or character sequence should be separated from the next character by a space. Here is an example for English "f" and "ee" sounds.

```
<mappings>
	<map>f ph gh</map> (multiple)
	<map>e ea ee ey y i</map> (multiple)
</mappings>
```

The `<mappings>` element can be especially useful for languages that use a lot of diacritics on vowels (like tone marks, nasal marks, accent marks, etc.) 

### `<noSuggestions flag="[flag]"/>`
Words signed with the flag defined in `<noSuggestions.../>` will never be suggested to the user as a proper spelling for a misspelled word. You can apply this flag to vulgar and obscene words to prevent them from being suggested to the user. See also the `<subStandard.../>` option under `<settings>`.

### `<warn flag="[flag]"/>`
**Hunspell documentation:**
> This flag is for rare words which are also often spelling mistakes.

### `<forbidWarn/>`
**Hunspell documentation:**
> Words with flag WARN aren't accepted by the spell checker using this parameter.

### `<maxCompoundSuggestions>[integer]</maxCompoundSuggestions>`
**Hunspell documentation:**
> Set max. number of suggested compound words (generated by compound rules). (The number of the suggested compound words may be greater from the same 1-character distance type.)
### `<maxNGramSuggestions>[integer]</maxNGramSuggestions>`

### `<maxDifference>[integer:0-10]</maxDifference>`
**Hunspell documentation:**
> Set the similarity factor for the n-gram suggestions (5 = default value, 0 = few, but min. 1, 10 = MAXNGRAMSUGS n-gram suggestions).

### `<onlyMaxDifference/>`
**Hunspell documentation:**
> Removing all bad ngram suggestions is allowed (default mode keeps one, see MAXDIFF).

### `<noSplitSuggestions/>`
**Hunspell documentation:**
> Disable split-word suggestions.

### `<suggestionsWithDots/>`
**Hunspell documentation:**
> Add dot(s) to suggestions, if input word terminates in dot(s). (Not for OpenOffice.org dictionaries, because OpenOffice.org has an automatic dot expansion mechanism.)


## `<compounds>...</compounds>`
The <suggestions> element contains settings and information designed to allow Hunspell to make better guesses when suggesting what word the user may have misspelled. It can contain the following elements, all of which are optional.

## `<affixes>...</affixes>`
TODO

### `<prefix>...</prefix> and <suffix>...</suffix>`
**Attributes:**
* flag [flag]
* cross [boolean] - can this affix combine with the opposite kind of affix (i.e. prefix with suffix or vice versa)

#### `<multiply><group>...</group></multiply>`
TODO

#### `<rule .../>`
**Attributes:**
* add [text]
* remove [text]
* where [regex]
* combineFlags [list of flags]
* morph [text]

TODO

#### `<tests>...</tests>`
TODO

##### `<good>Word List</good>`
TODO

##### `<bad>Word List</bad>`
TODO

# `<dictionaryFile>...</dictionaryFile>` **(optional)**
TODO

# `<thesaurusFile>...</thesaurusFile>` **(required)**
TODO