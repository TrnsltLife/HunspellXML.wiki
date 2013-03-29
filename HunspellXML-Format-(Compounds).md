[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
[AffixFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28AffixFile%29) &gt;
Compounds

***

# `<compounds>...</compounds>`
The `<compounds>...</compounds>` element and its contents give information about acceptable word compound formation in the 
language. See the Hunspell documentation for more information. All of these elements are _optional_.

```
<compounds>
	<breakChars>[list of chars]</breakChars>
	<compoundRules>...</compoudRules>
	<compoundPatterns>...</compoundPatterns>
	<compoundMin>[integer]</compoundMin>
	<compoundWordMax>[integer]</compoundWordMax>
	<compoundSyllables max="[integer]" vowels="aeiou"/>
	<syllableNum flags="[list of flags]"/>
	<compound flag="[flag]"/>
	<compoundBegin flag="[flag]"/>
	<compoundMiddle flag="[flag]"/>
	<compoundLast flag="[flag]"/>
	<onlyInCompound flag="[flag]"/>
	<compoundPermit flag="[flag]"/>
	<compoundForbid flag="[flag]"/>
	<compoundRoot flag="[flag]"/>
	<checkCompoundDuplicates/>
	<checkCompoundReplacements/>
	<checkCompoundCase/>
	<checkCompoundTriple/>
	<simplifiedTriple/>
	<forceUpperCase/>
</ compounds >
```