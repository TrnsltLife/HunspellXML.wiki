<img src="https://hunspellxml.googlecode.com/files/HX.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">&nbsp;&nbsp;
[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
[AffixFile](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28AffixFile%29) &gt;
Convert

***

# `<convert>...</convert>`
Hunspell allows you to specify input and output conversion tables. (See the Hunspell documentation and test files for ICONV and OCONV). These conversion tables are placed inside the `<convert>` element in HunspellXML.

```
<convert>
	<input from="s" to="?"/>
	<input from="t" to="?"/>
	<input from="S" to="?"/>
	<input from="T" to="?"/>

	<output to="s" from="?"/>
	<output to="t" from="?"/>
	<output to="S" from="?"/>
	<output to="T" from="?"/>
</convert>
```