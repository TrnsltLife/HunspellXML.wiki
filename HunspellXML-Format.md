The file format specification below is currently just an overview. To understand what is going on in a Hunspell 
dictionary, it is still important to reference the Hunspell-FileFormat.pdf file included with this document. Additional information is given for some of the elements of a HunspellXML file, but for information about what some of them do, you'll need to consult the [Hunspell documentation](http://sourceforge.net/projects/hunspell/files/Hunspell/Documentation/) or Hunspell test and example files included in the [Hunspell-1.3.2.tar.gz file](http://sourceforge.net/projects/hunspell/files/Hunspell/1.3.2/)

# Top Level Elements
The root `<hunspell>...</hunspell>` element can contain the following elements:
* `<suppress ... />` **(optional)**
* `<metadata>...</metadata>` **(optional)**
* `<affixFile>... </affixFile>` **(optional)**
* `<dictionaryFile>...</dictionaryFile>` **(optional)**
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

# `<metadata>...</metadata>` **(optional)**

# `<affixFile>...</affixFile>` **(required)**

# `<dictionaryFile>...</dictionaryFile>` **(optional)**

# `<thesaurusFile>...</thesaurusFile>` **(required)**