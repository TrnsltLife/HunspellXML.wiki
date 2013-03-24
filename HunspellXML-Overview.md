HunspellXML defines an XML format for creating [Hunspell](http://hunspell.sourceforge.net/) dictionaries, and a [Groovy](http://groovy.codehaus.org) library (which can be used in Java) for transforming dictionaries described in HunspellXML into the standard [Hunspell format](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/). 

# Benefits of Using HunspellXML
Defining your dictionary first in HunspellXML provides the following advantages over defining it directly in the raw Hunspell format:
* **Human-readable** - The HunspellXML file is human-readable and thus provides an excellent option for creating Hunspell dictionary source code, without having to learn all formatting options required to create a raw Hunspell dictionary and affix file.
* **Error checking** - The HunspellXML library provides some error checking for affix rules, including some restrictions that are not currently documented in the Hunspell documentation.
* **Plugin packaging** - The HunspellXML library provides utilities for creating packaged Hunspell dictionary plugins for Firefox, LibreOffice/OpenOffice, and Opera.
* **MyThes thesaurus** - HunspellXML also provides basic support for creating [MyThes](http://www.openoffice.org/lingucomponent/thesaurus.html) thesaurus files.
* **Testing** - In HunspellXML, you can define and export tests (correctly and incorrectly spelled words) to help verify that the Hunspell dictionary you create does what you intended.
* **Affix multiplication** - While Hunspell only provides the possibility to represent 3 levels of affixes, one method to get around this is to combine multiple affixes into one Hunspell affix slot. For example, the Lingala verb extensions (-am, -an, -el, -is, -ol), can combine with verb tense markers (-a, -i, -aka, -aki) which requires 20 rules to be typed in a raw Hunspell affix file (5 x 4). HunspellXML provides a &lt;multiply&gt; feature so you don't have to type all the combinations out. You only have to enter the rules from each affix group (9 rules instead of 20 for the Lingala example). For languages that need to combine lots of affix rules, this can be a significant improvement in readability and maintainability.

# Requirements
* [Java](http://java.oracle.com)
* The groovy-all-[version].jar library from the [Groovy](http://groovy.codehaus.org) distribution.
* The RelaxNG library (jing.jar) from [Thai Open Source](http://www.thaiopensource.com/relaxng/jing.html)