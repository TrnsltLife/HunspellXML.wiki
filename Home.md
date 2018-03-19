<img src="https://user-images.githubusercontent.com/280842/26846536-ce44bbea-4aae-11e7-8b7f-63787698ddef.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">

***

# Introduction
HunspellXML defines an XML format for creating [Hunspell](http://hunspell.sourceforge.net/) dictionaries, and a Java/[Groovy](http://groovy.codehaus.org) library for transforming dictionaries described in HunspellXML into the standard [Hunspell format](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/).

# Purpose of HunspellXML
Hunspell is a very flexible and powerful spell-check dictionary engine that has been used in a wide variety of  programs including Firefox, LibreOffice, OpenOffice, and Opera, as well as in other software. Nevertheless, the file format for specifying a Hunspell dictionary, although [documented](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/), is rather complex and 
difficult to master. HunspellXML aims to facilitate the process of creating Hunspell dictionaries by:
* providing a simple XML file format which is more human-readable than raw Hunspell files
* converting the XML to valid Hunspell affix and dictionary files
* creating Firefox, LibreOffice, OpenOffice, and Opera spell-check plugins automatically

# Benefits of Using HunspellXML
Defining your dictionary first in HunspellXML provides the following advantages over defining it directly in the raw Hunspell format:
* **Human-readable** - The HunspellXML file is human-readable and thus provides an excellent option for creating Hunspell dictionary source code, without having to learn all formatting options required to create a raw Hunspell dictionary and affix file.
* **Error checking** - The HunspellXML library provides some error checking for affix rules, including some restrictions that are not currently documented in the Hunspell documentation.
* **Plugin packaging** - The HunspellXML library provides utilities for creating packaged Hunspell dictionary plugins for Firefox, LibreOffice/OpenOffice, and Opera.
* **MyThes thesaurus** - HunspellXML also provides basic support for creating [MyThes](http://www.openoffice.org/lingucomponent/thesaurus.html) thesaurus files.
* **Testing** - In HunspellXML, you can define and export tests (correctly and incorrectly spelled words) to help verify that the Hunspell dictionary you create does what you intended.
* **Affix multiplication** - While Hunspell only provides the possibility to represent 3 levels of affixes, one method to get around this is to combine multiple affixes into one Hunspell affix slot. For example, the Lingala verb extensions (-am, -an, -el, -is, -ol), can combine with verb tense markers (-a, -i, -aka, -aki) which requires 20 rules to be typed in a raw Hunspell affix file (5 x 4). HunspellXML provides a `<multiply>` feature so you don't have to type all the combinations out. You only have to enter the rules from each affix group (9 rules instead of 20 for the Lingala example). For languages that need to combine lots of affix rules, this can be a significant improvement in readability and maintainability.

# Requirements
* [Java](http://java.oracle.com)
* The groovy-all-[version].jar library from the [Groovy](http://groovy.codehaus.org) distribution.
* The RelaxNG library (jing.jar) from [Thai Open Source](http://www.thaiopensource.com/relaxng/jing.html)
* The hunspell.jar library and its jna.jar dependency from [HunspellJNA](https://github.com/dren-dk/HunspellJNA)

# User Interface
To Do
<!--
If you don't want to write your own program to interface with the HunspellXML library, you can use the [HunspellXML Converter](https://github.com/TrnsltLife/HunspellXMLConverter). Just drop your HunspellXML file onto the running HunspellXML Converter window and it will automatically create your Hunspell dictionary, all the Hunspell plugins, as well as giving you a text area to try out the spell-check functionality of your new Hunspell dictionary.
-->

# Command Line Utility
If you download version 1.8 or above from the [releases](https://github.com/TrnsltLife/HunspellXML/releases), you will be able to use the command line utility to convert HunspellXML to Hunspell or vice versa. Read more about it on the [Command Line Tool](wiki/Command-Line-Tool) page.

# Getting Started
* Read through the [Getting Started Tutorial](wiki/Getting-Started) to build your first simple HunspellXML file.
* Browse through the [HunspellXML File Format Overview](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) and its subsections
* Read more about creating affixation rules and HunspellXML's powerful `<multiply><group>` syntax in [Creating Affixation Rules: an Example with Lingala Verbs](wiki/Affix-Rules:-Lingala-Verb-Example)
* Read about [Undocumented Hunspell Constraints](wiki/Affix-Rules:-Undocumented Hunspell Constraints)

# HunspellXML File Format Reference
* [HunspellXML File Format Overview](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format)
* [Metadata](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Metadata%29)
* [AffixFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28AffixFile%29)
    * [Affixes](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29)
    * [Compounds](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Compounds%29)
    * [Convert](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Convert%29)
    * [Settings](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29)
    * [Suggestions](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Suggestions%29)
* [DictionaryFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28DictionaryFile%29)
* [ThesaurusFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28ThesaurusFile%29)
* [Tests](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Tests%29)

# Tips for Designing Your Dictionary Definition
* Affix Rules
    * [Creating Affixation Rules: an Example with Lingala Verbs](wiki/Affix-Rules:-Lingala-Verb-Example)
    * [Lingala Verb Example HunspellXML File](wiki/Affix-Rules:-Lingala-Verb-Example-XML)
    * [Creating a Position Class Chart](wiki/Affix-Rules:-Creating-a-Position-Class-Chart)
    * [Undocumented Hunspell Constraints](wiki/Affix-Rules:-Undocumented-Hunspell-Constraints)
* Suggestion Rules
    * [ASpell Phonetic Code Documentation](wiki/Suggestion-Rules:-ASpell-Phonetic-Code-Documentation)
* Other Tips
    * [Export a Hunspell dictionary from FLEx (Field Works Language Explorer)](wiki/Other-Tips:-Export-a-Hunspell-Dictionary-from-FLEx)
    * [Add Your Language to LibreOffice](wiki/Other-Tips:-Add-Your-Language-to-LibreOffice)