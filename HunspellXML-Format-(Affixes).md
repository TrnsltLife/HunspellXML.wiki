<img src="https://hunspellxml.googlecode.com/files/HX.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">&nbsp;&nbsp;
[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
[AffixFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28AffixFile%29) &gt;
Affixes

***

# `<affixes>...</affixes>`
The `<affixes>...</affixes>` element contains all the morphological rules for the dictionary governing how prefixes and suffixes may attach to different classes of words. These rules are separated into two types: `<prefix>` rules and `<suffix>` rules.

```
<affixes>
<prefix flag="[flag]" cross="[boolean]">
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule ... />
	<rule ... />
</prefix>
<prefix flag="[flag]" cross="[boolean]">
	<multiply>
		<group>
			<rule ... />
			<rule ... />
			<rule ... />
		</group>
		<group>
			<rule ... />
			<rule ... />
			<rule ... />
			<rule ... />
		</group>
	</multiply>
</prefix>
<suffix flag="[flag]" cross="[boolean]">
	<rule ... />
	<rule ... />
	<rule ... />
	<rule ... />
</suffix>
</affixes>
```

# `<prefix>...</prefix>` and `<suffix>...</suffix>`
**Attributes:**
* flag [flag] - The flag that identifies this set of prefix or suffix rules
* cross [boolean] _optional_ - Indicates whether this affix can combine with the opposite kind of affix (i.e. prefix with suffix or vice versa)

Each `<prefix>` or `<suffix>` has a required **flag** attribute that identifies the group of prefix or suffix rules that are grouped inside it. The words in the dictionary may contain a reference to this flag, which indicates that the word may combine with the prefixes or suffixes defined by the rules inside the `<prefix>` or `<suffix>` element.

For example, given a word in the dictionary:
```
<dictionaryFile>
	<words flags="NS"><!--these words will combine with the NS suffix rules below-->
	dog
	cat
	ostrich
	fish
	octopus
	fox
	</words>
</dictionaryFile>
```
and given the following affix rules:
```
<affixes>
	<suffix flag="NS">
		<rule add="s" where="[^hsx]" /> <!--add 's' to words not ending in 'h', 's', or 'x'-->
		<rule add="es" where="[hsx]" /> <!--add 'es' to words ending in 'h', 's', or 'x'-->
	</suffix>
</affixes>
```

The set of noun pluralization suffix rules identified by the flag NS allows the words in the dictionary signed with the NS flag to add -s and -es suffixes, so that all of the following words would be recognized by Hunspell:
```
dog	dogs
cat	cats
ostrich	ostriches
fish	fishes
octopus	octopuses
fox	foxes
```

Note that since the word 'dog' does not end in 'h', 's', or 'x', it will never combine with the second NS rule to produce <u>doges</u>.

# `<rule .../>`
**Attributes:**
* add [text] _optional_
* remove [text]  _optional_
* where [regex]  _optional_
* combineFlags [list of flags]  _optional_
* morph [text] _optional_

TODO

# `<multiply><group>...</group></multiply>`
TODO