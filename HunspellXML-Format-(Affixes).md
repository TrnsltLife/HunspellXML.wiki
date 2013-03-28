[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
[AffixFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28AffixFile%29) &gt;
Affixes

***

# `<affixes>...</affixes>`
```
<affixes>
<prefix flag="[flag]" cross="[boolean]">
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
</prefix>
<prefix flag="[flag]" cross="[boolean]">
	<multiply>
		<group>
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
		</group>
		<group>
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
			<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
		</group>
	</multiply>
</prefix>
<suffix flag="[flag]" cross="[boolean]">
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
	<rule add="[text]" remove="[text]" where="[regex]" morph="[morph]" combineFlags="[list of flags]" />
</suffix>
</affixes>
```

# `<prefix>...</prefix>` and `<suffix>...</suffix>`
**Attributes:**
* flag [flag] - The flag that identifies this set of prefix or suffix rules
* cross [boolean] _optional_ - Indicates whether this affix can combine with the opposite kind of affix (i.e. prefix with suffix or vice versa)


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