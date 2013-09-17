# Lingala Verb Example

This example will guide you through the process involved in creating HunspellXML affixation rules for a simplified analysis of Lingala verbs.

## Create a Position Class Chart

When designing your affixation rules, it can be very helpful to first create position class charts to help describe the morphology of the different classes of words in your language (e.g. nouns, verbs, etc.)

The process of creating a position class chart is described in Paul Kroeger's book [Analyzing Grammar: An Introduction](http://books.google.com/books?id=rSglHbBaNyAC&pg=PA19&lpg=PA19&dq=morpheme+position+class+chart&source=bl&ots=j9ru_mrfTW&sig=WGOGjauYa6BiIURe8oATSijQveM&hl=en&sa=X&ei=oTdtUZ61HMjGtQbvhoG4Dw&redir_esc=y#v=onepage&q=morpheme%20position%20class%20chart&f=false)

## Position Class Chart of Lingala Verbs

Let's assume that a linguist has analyzed Lingala and presented us with the following position class chart. With this in hand, we're now ready to begin creating the HunspellXML that will allow the spell checker to create valid spelling rules based on this information.

<table>
<thead>
<tr>
	<td>Subject (-3)</td>
	<td>Tense/Aspect (-2)</td>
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
	<tr><td>na- (1sg)</td></tr>
	<tr><td>o- (2sg)</td></tr>
	<tr><td>a- (3sg anim.)</td></tr>
	<tr><td>e- (3sg inanim.)</td></tr>
	<tr><td>to- (1pl)</td></tr>
	<tr><td>bo- (2pl)</td></tr>
	<tr><td>ba- (3pl)</td></tr>
	</table>
</td>

<td valign="center">
<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>Ø-<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;
</td>

<td valign="center" rowspan="4">
	<table>
	<tr><td>Ø-</td></tr>
	<tr><td>mi- (reflexive)</td></tr>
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
	<tr><td>-ol (reversive)</td></tr>
	<tr><td>-is (causative)</td></tr>
	<tr><td>-el (appropriate)</td></tr>
	<tr><td>-am (passive)</td></tr>
	<tr><td>-an (reciprocal)</td></tr>
	</table>
</td>

<td valign="center">
	<table>
	<tr><td>-i (present perfect)</td></tr>
	<tr><td>-a (simple present)</td></tr>
	<tr><td>-aka (habitual)</td></tr>
	<tr><td>-aki (undefined past)</td></tr>
	<tr><td>-aka (undefined distant past)</td></tr>
	</table>
</td>
</tr>

<tr>
<!-- td -->
<td>ko- (future)</td>
<!-- td -->
<!-- td -->
<!-- td -->
<td rowspan="3">-a</td>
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
<td>ko- (infinitive)</td>
<!-- td -->
<!-- td -->
<!-- td -->
<!-- td -->
</tr>
</tbody>
</table>

A few notes about the chart:
* The verb root (0) must always be present
* Positions (-1) and (+1) are always optional
* There are three different rows in the table that define requirements for how positions (-3), (-2), and (+2) must combine:
    * a subject marker from the top row (na/o/a/etc.) and a tense/aspect marker from the top row (+2)
    * a subject marker from the middle row (Ø or bo-), Ø- for the tense/aspect marker, and -a (imperative) in position (+2)
    * a null subject marker, the ko- (infinitive) marker, and -a in position (+2)
* The extension (+1) and reflexive (-1) affixes are always optional.
* None of the subject markers (-3) may occur with the infinitive (-2).
* The future (-2) always combines only with tense/aspect "-a" (+2).