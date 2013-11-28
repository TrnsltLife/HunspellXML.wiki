# Lingala Verb Example

This example will guide you through the process involved in creating HunspellXML affixation rules for a simplified analysis of regular Lingala verbs.

A sample HunspellXML file that uses these affix rule can be found [here](https://github.com/TrnsltLife/HunspellXML/wiki/Affix-rules:-lingala-verb-example-xml).

## Create a Position Class Chart

When designing your affixation rules, it can be very helpful to first create position class charts to help describe the morphology of the different classes of words in your language (e.g. nouns, verbs, etc.)

The process of creating a position class chart is described in Paul Kroeger's book [Analyzing Grammar: An Introduction](http://books.google.com/books?id=rSglHbBaNyAC&pg=PA19&lpg=PA19&dq=morpheme+position+class+chart&source=bl&ots=j9ru_mrfTW&sig=WGOGjauYa6BiIURe8oATSijQveM&hl=en&sa=X&ei=oTdtUZ61HMjGtQbvhoG4Dw&redir_esc=y#v=onepage&q=morpheme%20position%20class%20chart&f=false)

## Position Class Chart of Lingala Verbs

Let's assume that a linguist has analyzed Lingala and presented us with the following position class chart. With this in hand, we're now ready to begin creating the HunspellXML that will allow the spell checker to create valid spelling rules based on this information.

### Standard Position Chart
<table>
<thead>
<tr>
	<td>Subject (-3)</td>
	<td>Tense (-2)</td>
	<td>Reflexive (-1)</td>
	<td>Verb Root (0)</td>
	<td>Extension (+1)</td>
	<td>Tense/Aspect (+2)</td>
</tr>
</thead>
<tbody>
<tr>
<td valign="center" rowspan="2">
	<table>
	<tr><td>na- (1s)</td></tr>
	<tr><td>o- (2s)</td></tr>
	<tr><td>a- (3s.anim)</td></tr>
	<tr><td>e- (3s.inan)</td></tr>
	<tr><td>to- (1p)</td></tr>
	<tr><td>bo- (2p)</td></tr>
	<tr><td>ba- (3p)</td></tr>
	</table>
</td>

<td valign="center">
<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>Ø-<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;
</td>

<td valign="center" rowspan="4">
	<table>
	<tr><td>Ø-</td></tr>
	<tr><td>mi- (reflex.)</td></tr>
	</table>
</td>

<td valign="center" rowspan="4">
	<table>
	<tr><td>zal (be)</td></tr>
	<tr><td>ling (love)</td></tr>
	<tr><td>lamb (cook)</td></tr>
	<tr><td>luk (look for)</td></tr>
	<tr><td>kom (write)</td></tr>
	<tr><td>li (eat)</td></tr>
	</table>
</td>

<td valign="center" rowspan="4">
	<table>
	<tr><td>-Ø</td></tr>
	<tr><td>-ol (revers.)</td></tr>
	<tr><td>-is (caus.)</td></tr>
	<tr><td>-el (approp.)</td></tr>
	<tr><td>-am (pass.)</td></tr>
	<tr><td>-an (recipr.)</td></tr>
	</table>
</td>

<td valign="center">
	<table>
	<tr><td>-i (pres. perf.)</td></tr>
	<tr><td>-a (simp. pres.)</td></tr>
	<tr><td>-aka (habit.)</td></tr>
	<tr><td>-aki (undef. past)</td></tr>
	<tr><td>-aka (undef. distant past)</td></tr>
	</table>
</td>
</tr>

<tr>
<!-- td -->
<td>ko- (future)</td>
<!-- td -->
<!-- td -->
<!-- td -->
<td rowspan="3">
	<table>
	<tr><td valign="center" rowspan="3">-a</td><td>(future)</td></tr>
	<tr><!-- td --><td>(imperative)</td></tr>
	<tr><!-- td --><td>(infinitive)</td></tr>
	</table>
</td>
</tr>

<tr>
<td>
	<table>
	<tr><td>Ø- (2sg)</td></tr>
	<tr><td>bo- (2pl)</td></tr>
	</table>
</td>
<td>Ø-</td>
<!-- td -->
<!-- td -->
<!-- td -->
<!-- td -->
</tr>

<tr>
<td>Ø-</td>
<td>ko- (infinit.)</td>
<!-- td -->
<!-- td -->
<!-- td -->
<!-- td -->
</tr>
</tbody>
</table>

## Schematic Chart with Flow Arrows
A more schematic version of this table might look like this:

<table>
<thead>
<tr><td>Prefix 3</td><td></td><td>Prefix 2</td><td></td><td>Prefix 1</td><td></td><td>Root</td><td></td><td>Suffix 1</td><td></td><td>Suffix 2</td></tr>
</thead>
<tbody>
<tr>
<td valign="center" rowspan="2">
[Subject]
</td>
<td>→</td>
<td valign="center">
[Nothing]
</td>
<td>→</td>
<td valign="center" rowspan="4">
(Reflexive)
</td>
<td>→</td>
<td valign="center" rowspan="4">
[Verb Root]
</td>
<td>→</td>
<td valign="center" rowspan="4">
(Extension)
</td>
<td>→</td>
<td valign="center">
[Tense/Aspect]
</td>
</tr>

<tr>
<!-- td -->
<td>→</td>
<td>[Future]</td>
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<td rowspan="3">
[Final -a Vowel]
</td>
</tr>

<tr>
<td>
[Imperative Subject]
</td>
<td>→</td>
<td>[Nothing]</td>
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
</tr>

<tr>
<td>[Nothing]</td>
<td>→</td>
<td>[Infinitive]</td>
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
</tr>
</tbody>
</table>

* Obligatory nodes are in [square brackets].
* Nodes in (parentheses) are optional.
* [Nothing] indicates a blank node (i.e. nothing goes there).

In working through this presentation of the data, you're meant to start in a cell at the left and work through on the same level all the way across the chart. The cell you end in should be in the same row as the cell you started in. Of course, the [Subject], (Reflexive), [Verb Root], and [Final -a Vowel] nodes occupy more than one row, but you should still be able to follow the flow of arrows at the level of a single row. That represents the valid spelling for all Lingala verbs in this model.

### Affix Slot Limitations in Hunspell
There is a problem with these charts though. We can't transfer these ideas directly into Hunspell, because Hunspell has a maximum limit of three affix slots that can be defined in addition to the root word in the dictionary. That's a problem because our chart above has 3 prefix slots and 2 suffix slots: a total of 5. (Hunspell also limits these 3 affixes to being a combination of either 2 prefixes and 1 suffix, or 1 prefix and 2 suffixes.)

Fortunately, we can cross-multiply the affixes from one slot with a neighboring slot, and reduce the number of affix slots. This comes at a cost of having to specify more affix rules. For example, cross-multiplying the 7 "Subject" prefixes with the 2 affixes in the "Reflexive" prefix (null prefix and "mi-") would result in 14 rules. Forunately, HunspellXML makes it easier to specify these rules using the `<multiply><group>...</group></multiply>` syntax.

In this chart, we combine neighboring affixes to further simplify the schematic chart above, leaving us with just a single prefix slot and a single suffix slot.

<table>
<thead>
<tr><td>Prefix 1</td><td></td><td>Root</td><td></td><td>Suffix 1</td></tr>
</thead>
<tbody>
<tr>
<td valign="center">
1. [Subject+Reflexive](SU)
</td>
<td>→</td>
<td valign="center" rowspan="4">
[Verb Root]
</td>
<td>→</td>
<td valign="center">
5. [Extension+Tense/Aspect](ET)
</td>
</tr>

<tr>
<td>2. [Subject+Future+Reflexive](SF)</td>
<td>→</td>
<!-- td -->
<td>→</td>
<td rowspan="3">
6. [Extension+Final -a Vowel](EA)
</td>
</tr>

<tr>
<td>
3. [Imperative Subject+Reflexive](IS)
</td>
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
</tr>

<tr>
<td>4. [Infinitive+Reflexive](IF)</td>
<td>→</td>
<!-- td -->
<td>→</td>
<!-- td -->
</tr>
</tbody>
</table>

## Rule Definitions

As you can see, there are a total of 6 affixation rules that need to be defined.

Since a suffix is always required, and prefixes are optional in some cases, we will create the suffix rules first, and then create the prefix rules.

### Rule 1: [Subject+Reflexive]
Looking back at the [Standard Position Chart](https://github.com/TrnsltLife/HunspellXML/wiki/Affix-rules:-lingala-verb-example#standard-position-chart), we can see that we need to create a rule that combines the subject prefix na/o/a/e/to/bo/ba with either a null or mi- prefix for the reflexive slot.

Since there are two prefix slots that we are combining together into one Hunspell affix slot, we need to use the HunspellXML [`<multiply><group>...</group></multiply>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29#multiplygroupgroupmultiply) elements to describe these rules.

```
<prefix flag="SU" cross="true">
	<multiply>
		<group>
			<!-- simple subject prefixes -->
			<rule add="na" remove="0" where="." combineFlags="NA ET"/>
			<rule add="o" remove="0" where="." combineFlags="NA ET"/>
			<rule add="a" remove="0" where="." combineFlags="NA ET"/>
			<rule add="e" remove="0" where="." combineFlags="NA ET"/>
			<rule add="to" remove="0" where="." combineFlags="NA ET"/>
			<rule add="bo" remove="0" where="." combineFlags="NA ET"/>
			<rule add="ba" remove="0" where="." combineFlags="NA ET"/>
		</group>
		<group>
			<!-- null morpheme or "mi-" reflexive morpheme -->
			<rule add="" remove="0" where="." combineFlags="NA ET"/>
			<rule add="mi" remove="0" where="." combineFlags="NA ET"/>
		</group>
	</multiply>
</prefix>
```

The basic usage of the [`<prefix>` and `<suffix>` elements](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29#prefixprefix-and-suffixsuffix)
and the [`<rule .../>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29#rule-) are described [here](HunspellXML-Format-%28Affixes%29).

In the code above:
* `flag="SU"` is the shorthand name for this rule which can be referred to by a root word in the dictionary wordlist file, and by other affix rules.
* `cross="true"` means that this prefix rule is allowed to combine with suffix rules, thus "crossing" over the root word in position slot 0.
* the `<multiply>` element signals that instead of a set of simple rules, this prefix will contain several groups of rules. Each group will be cross-multiplied with each other group to create a much longer list of affix rules.
* the `<group>` elements (there should be at least two) contain a list of `<rule.../>` elements.
* in the `<rule.../>` element:
    * `add="na"` means that "na" should be added as a prefix to the word.
	* `remove="0"` means that nothing should be removed from the front of the word before adding the "na" prefix.
	* where="." is a simplified regular expression, indicating that the "na" can be added to any word no matter what character the word starts with.
	* combineFlags="NA ET" - this rule indicates what other prefix or suffix rules this rule may combine with.
	    * In this case, the rule may combine with the "ET" rule. We'll define that rule below in Rule 5: [Extension+Tense/Aspect]. 
		* The "NA" presupposes that in the `<settings>` section of the affix file, we have specified a settings rule like this: `<needAffix flag="NA"/>`. The "needAffix" element creates a flag we can use to mean that the current word or affix rule cannot stand alone. It must be combined with another affix before it results in a valid word. You can see what this means when you look at the chart. It's not sufficient to have a position -2 slot (subect) and the root word. A tense suffix is also required. So the "combineFlags" rule is saying that these rules *must* be combined with another affix rule to be valid, and that the (only) affix rule that it can combine with in this case is "ET".

In this case, the prefix rule above is equivalent to writing out each individual rule like this:
```
<prefix flag="SU" cross="true">
	<!-- simple subject prefixes -->
	<rule add="na" remove="0" where="." combineFlags="NA ET"/>
	<rule add="o" remove="0" where="." combineFlags="NA ET"/>
	<rule add="a" remove="0" where="." combineFlags="NA ET"/>
	<rule add="e" remove="0" where="." combineFlags="NA ET"/>
	<rule add="to" remove="0" where="." combineFlags="NA ET"/>
	<rule add="bo" remove="0" where="." combineFlags="NA ET"/>
	<rule add="ba" remove="0" where="." combineFlags="NA ET"/>
	<!-- subject prefixes plus the "mi-" reflexive morpheme -->
	<rule add="nami" remove="0" where="." combineFlags="NA ET"/>
	<rule add="omi" remove="0" where="." combineFlags="NA ET"/>
	<rule add="ami" remove="0" where="." combineFlags="NA ET"/>
	<rule add="emi" remove="0" where="." combineFlags="NA ET"/>
	<rule add="tomi" remove="0" where="." combineFlags="NA ET"/>
	<rule add="bomi" remove="0" where="." combineFlags="NA ET"/>
	<rule add="bami" remove="0" where="." combineFlags="NA ET"/>
</prefix>
```

### Rule 2: [Subject+Future+Reflexive]
Now we create similar prefix multiply group rules for the subject + future morphemes. Note that the <`prefix flag="SF" cross="true">` is different from above. We're specifying a different rule so it gets a different flag name - "SF" for "Subject + Future". (What you choose for the flag can be arbitrary as long as it is unique among your prefix and affix definitions. But it's helpful to use a code that is a mnemonic for something as in this case.)

Also note that while the "SU" prefix rules required ("NA") combination with the "ET" rule (Extension + Tense), the future rule requires ("NA") combination with the "EA" rule (Extension + A-vowel) which we'll define below.

```
<prefix flag="SF" cross="true">
	<multiply>
		<group>
			<!-- Subject prefixes -->
			<rule add="na" remove="0" where="." combineFlags="NA EA"/>
			<rule add="o" remove="0" where="." combineFlags="NA EA"/>
			<rule add="a" remove="0" where="." combineFlags="NA EA"/>
			<rule add="e" remove="0" where="." combineFlags="NA EA"/>
			<rule add="to" remove="0" where="." combineFlags="NA EA"/>
			<rule add="bo" remove="0" where="." combineFlags="NA EA"/>
			<rule add="ba" remove="0" where="." combineFlags="NA EA"/>
		</group>
		<group>
			<!-- Future morpheme -->
			<rule add="ko" remove="0" where="." combineFlags="NA EA"/>
		</group>
		<group>
			<!-- null morpheme or "mi-" reflexive morpheme -->
			<rule add="" remove="0" where="." combineFlags="NA EA"/>
			<rule add="mi" remove="0" where="." combineFlags="NA EA"/>
		</group>
	</multiply>
</prefix>
```

The above prefix multiply group maintains a clear distinction between the three slots - subject, future, and reflexive. It would be fine though to combine the future "ko" slot with the reflexive "mi" slot to result in the following prefix multiply group.

```
<prefix flag="SF" cross="true">
	<multiply>
		<group>
			<!-- Subject prefixes -->
			<rule add="na" remove="0" where="." combineFlags="NA EA"/>
			<rule add="o" remove="0" where="." combineFlags="NA EA"/>
			<rule add="a" remove="0" where="." combineFlags="NA EA"/>
			<rule add="e" remove="0" where="." combineFlags="NA EA"/>
			<rule add="to" remove="0" where="." combineFlags="NA EA"/>
			<rule add="bo" remove="0" where="." combineFlags="NA EA"/>
			<rule add="ba" remove="0" where="." combineFlags="NA EA"/>
		</group>
		<group>
			<!-- Future ko- morpheme + null morpheme or "mi-" reflexive morpheme -->
			<rule add="ko" remove="0" where="." combineFlags="NA EA"/>
			<rule add="komi" remove="0" where="." combineFlags="NA EA"/>
		</group>
	</multiply>
</prefix>
```

### Rule 3: [Imperative Subject+Reflexive]
Here is one way to write the rules for the imperative+reflexive prefixes:
```
<prefix flag="IS" cross="true">
	<multiply>
		<group>
			<rule add="" remove="0" where="." combineFlags="NA EA"/>
			<rule add="bo" remove="0" where="." combineFlags="NA EA"/>
		</group>
		<group>
			<rule add="" remove="0" where="." combineFlags="NA EA"/>
			<rule add="mi" remove="0" where="." combineFlags="NA EA"/>
		</group>
	</multiply>
</prefix>
```

But since there are only two rules in each group, it might actually be easier to just specify the four necessary rules. This depends on individual preference however. Less typing, or greater similarity with the position class chart?

```
<prefix flag="IS" cross="true">
	<rule add="" remove="0" where="." combineFlags="NA EA"/>
	<rule add="bo" remove="0" where="." combineFlags="NA EA"/>
	<rule add="mi" remove="0" where="." combineFlags="NA EA"/>
	<rule add="bomi" remove="0" where="." combineFlags="NA EA"/>
</prefix>
```

### Rule 4: [Infinitive+Reflexive]
The infinitive+reflexive rule can be described with just two rules: ko+null and ko+mi. So it doesn't make sense to encapsulate them in a prefix multiply group. Let's just use a set of simple prefix rules:

```
<prefix flag="IF" cross="true">
	<rule add="ko" remove="0" where="." combineFlags="NA EA"/>
	<rule add="komi" remove="0" where="." combineFlags="NA EA"/>
</prefix>
```

### Rule 5: [Extension+Tense/Aspect]
Now we need to write the suffix rules. For the extension+tense rule, which combines the extension slot and the tense/aspect slot, the power of affix multiply groups can really be seen. Our suffix multiply group should look like this:

```
<suffix flag="ET" cross="true">
	<multiply>
		<group>
			<!-- null morpheme and verb extension morphemes -->
			<rule add="" remove="0" where="."/>
			<rule add="ol" remove="0" where="."/>
			<rule add="is" remove="0" where="."/>
			<rule add="el" remove="0" where="."/>
			<rule add="am" remove="0" where="."/>
			<rule add="an" remove="0" where="."/>
		</group>
		<group>
			<rule add="a" remove="0" where="."/>
			<rule add="i" remove="0" where="."/>
			<rule add="aka" remove="0" where="."/>
			<rule add="aki" remove="0" where="."/>
		</group>
	</multiply>
</suffix>
```

If we weren't using the affix multiply group, we would have to write the rules like this:

```
<suffix flag="ET" cross="true">
	<rule add="a" remove="0" where="."/>
	<rule add="ola" remove="0" where="."/>
	<rule add="isa" remove="0" where="."/>
	<rule add="ela" remove="0" where="."/>
	<rule add="ama" remove="0" where="."/>
	<rule add="ana" remove="0" where="."/>
	
	<rule add="i" remove="0" where="."/>
	<rule add="oli" remove="0" where="."/>
	<rule add="isi" remove="0" where="."/>
	<rule add="eli" remove="0" where="."/>
	<rule add="ami" remove="0" where="."/>
	<rule add="ani" remove="0" where="."/>

	<rule add="aka" remove="0" where="."/>
	<rule add="olaka" remove="0" where="."/>
	<rule add="isaka" remove="0" where="."/>
	<rule add="elaka" remove="0" where="."/>
	<rule add="amaka" remove="0" where="."/>
	<rule add="anaka" remove="0" where="."/>

	<rule add="aki" remove="0" where="."/>
	<rule add="olaki" remove="0" where="."/>
	<rule add="isaki" remove="0" where="."/>
	<rule add="elaki" remove="0" where="."/>
	<rule add="amaki" remove="0" where="."/>
	<rule add="anaki" remove="0" where="."/>
</suffix>
```

That's a lot more typing! It's a lot easier to make mistakes, and a lot harder to update and maintain. And you can imagine that in some languages with even more morpheme combinations, the rules could become completely unmanageable without the use of affix multiply groups.

### Rule 6: [Extension+A-vowel]
The extension+a-vowel rule is simpler. It only has two position slots, and one of those slots only has one option (the -a vowel). So it's reasonable to use a simple suffix rule and skip the multiply group.

```
<suffix flag="EA" cross="true">
	<rule add="a" remove="0" where="."/>
	<rule add="ola" remove="0" where="."/>
	<rule add="isa" remove="0" where="."/>
	<rule add="ela" remove="0" where="."/>
	<rule add="ama" remove="0" where="."/>
	<rule add="ana" remove="0" where="."/>
</suffix>
```

## Chaining the Rules Together

### Start with the Dictionary Words
We always start our rule chain with a word in a dictionary. Each word in the dictionary specifies what (if any) affixation rules can apply to it. Without specifying any affixation rules, only the word as written in the dictionary list will be accepted as validly spelled.

In this toy Lingala dictionary, we are only concerning ourselves with verbs. In the separate dictionary file, or in the [`<dictionaryFile>`](HunspellXML-Format-%28DictionaryFile%29) section of the HunspellXML file, we need to give a list of Lingala verbs. For example:

```
<dictionaryFile>
	<words>
		zal
		ling
		lamb
		luk
		kom
		li
	</words>
</dictionaryFile>
```

These dictionary words don't specify what affixation rules they are allowed to combine with, so the spell checker would only recognize these words: "zal", "ling", etc. But that isn't right, because "zal", "ling", etc. are just the bare verb roots, and those aren't valid words in Lingala.

We need to specify the affixation rules for these words.

### Specifying the Affixation Rules
We want our verb roots to combine with one of the four prefix rules, and we want the resulting word fragment to combine with one of the two suffix rules.

<table>
<tr>
<td valign="center" rowspan="2">Dictionary Word</td>
<td valign="center">→<br>(NA)</td>
<td valign="center">SU</td>
<td valign="center">→<br>(NA)</td>
<td valign="center">ET</td>
</tr>
<tr>
<td valign="center">→<br>(NA)</td>
<td valign="center">SF<br>IS<br>IF</td>
<td valign="center">→<br>(NA)</td>
<td valign="center">ET<br>EA</td>
</tr>
</table>

### The Hunspell Way (one rule set per word)
One way to specify the affixation rules is to use the Hunspell method of specifying affixation rules: `word/FlAg`. That is,
* The dictionary word
* A slash /
* A list of affixation rule flags.
    * Two letter flags are placed right next to each other, e.g. NA, SU, SF, IS, IF becomes NASUSFISIF
    * One letter flags are placed right next to each other, e.g. N, U, F, S, I becomes NUFSI
    * Numeric flags are separated by commas, e.g. 93,12,9
* (Optionally: a tab followed by a list of morpheme rules. We're not going to deal with that here.)

We need to write the rules that connect the bare verb roots "zal", "ling", etc. to the affix rules that will lead to complete words. We can do that by specifying the affix rules for each word individually like this:

```
<dictionaryFile>
	<words>
		zal/NASUSFISIF
		ling/NASUSFISIF
		lamb/NASUSFISIF
		luk/NASUSFISIF
		kom/NASUSFISIF
		li/NASUSFISIF
	</words>
</dictionaryFile>
```

### The HunspellXML Way (one rule set per group)
Or we can indicate that the same affix rules apply for every word inside the `<words>...</words>` block lke this:

```
<dictionaryFile>
	<!-- Verb roots -->
	<words flags="NA SU SF IS IF">
		zal
		ling
		lamb
		luk
		kom
		li
	</words>
	<!-- Noun roots -->
	<words flags="...">
		...
	</words>
</dictionaryFile>
```

This way you can specify the possible affixation rules just once per `<words>...</words>` block. And separate each class or words into its own `<words>...</words>` block.

In Lingala, you might create one block for regular verbs, one block for nouns of class 1/2, one block for nouns of class 3/4, and so on. In Spanish, you might create one block for each of the -ar, -er, and -ir verbs, several blocks for different kinds of noun plurals, and so on.

### Connecting Additional Rules
By adding these affixation rules to the word list, we specify which affixation rules may apply to the word in the dictionary. Only one of the rules may be chosen. And special rules like "NA" which we declared to stand for the "needAffix" rule will not be followed at all - they change how the other rules are applied. So in the case of our wordlist above, `<words flags="NA SU SF IS IF">` means that one of the following affixation rules *must* be applied before the word can be valid:
* SU
* SF
* IS
* IF

Once the dictionary word connects to the first affixation rule, that affixation rule can specify that additional rules may apply, using the `<rule .../>` element's `combineFlags` attribute. These rules can be optional or required also, depending on whether a "needAffix" flag is set.

In the rules we already created above, we used the `combineFlags` attribute to connect the "SU" rule to the "ET" rule, and the "SF", "IS", and "IF" rules to the "EA" rule. We used the setting `<needAffix flag='NA'/>` and added it to the "SU", "SF", "IS", and "IF" `combineFlags` attribute. That means that the word can never stop at just the "SU", "SF", "IS", or "IF" rule. Additional rules must be processed. (i.e. just like the bare verb root "zal" is not valid by itself, neither is "nazal" or "kozal". A suffix needs to be added, e.g. "nazala".)

## Putting it All Together
A sample HunspellXML file that uses these affix rule can be found [here](https://github.com/TrnsltLife/HunspellXML/wiki/Affix-rules:-lingala-verb-example-xml).


