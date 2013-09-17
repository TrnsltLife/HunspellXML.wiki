# Lingala Verb Example

This example will guide you through the process involved in creating HunspellXML affixation rules for a simplified analysis of Lingala verbs.

## Create a Position Class Chart

When designing your affixation rules, it can be very helpful to first create position class charts to help describe the morphology of the different classes of words in your language (e.g. nouns, verbs, etc.)

The process of creating a position class chart is described in Paul Kroeger's book [Analyzing Grammar: An Introduction](http://books.google.com/books?id=rSglHbBaNyAC&pg=PA19&lpg=PA19&dq=morpheme+position+class+chart&source=bl&ots=j9ru_mrfTW&sig=WGOGjauYa6BiIURe8oATSijQveM&hl=en&sa=X&ei=oTdtUZ61HMjGtQbvhoG4Dw&redir_esc=y#v=onepage&q=morpheme%20position%20class%20chart&f=false)

## Position Class Chart of Lingala Verbs

Let's assume that a linguist has analyzed Lingala and presented us with the following position class chart. With this in hand, we're now ready to begin creating the HunspellXML that will allow the spell checker to create valid spelling rules based on this information.

<table>
<tr><td>Subject Marker (-3)</td><td>Tense/Aspect (-2)</td><td>Reflexive (-1)</td><td>Verb Root (0)</td><td>Extension (+1)</td><td>Tense/Aspect (+2)</td></tr>
<tr><td>na- (1sg)</td><td>Ø</td><td>Ø</td><td>zal (to be)</td><td>Ø</td><td>-i (present perfect)</td></tr>
<tr><td>o- (2sg)</td><td>"</td><td>mi- (reflexive)</td><td>ling (to love)</td><td>-ol (reversive)</td><td>-a (simple present)</td></tr>
<tr><td>a- (3sg animate)</td><td>"</td><td>"</td><td>lamb (to cook)</td><td>-is (causative)</td><td>-aka (recurrent present)</td></tr>
<tr><td>e- (3sg inanimate)</td><td>"</td><td>"</td><td>luk (to look for)</td><td>-el (applicative)</td><td>-aki (undefined past)</td></tr>
<tr><td>to- (1pl)</td><td>"</td><td>"</td><td>kom (write)</td><td>-am (passive)</td><td>-aka (undefined distant past)</td></tr>
<tr><td>bo- (2pl)</td><td>"</td><td>"</td><td>"</td><td>-an (reciprocal)</td><td></td></tr>
<tr><td>ba- (3pl)</td><td>ko- (future)</td><td>"</td><td>"</td><td>"</td><td>-a (future)</td></tr>
<tr><td></td><td></td><td>"</td><td>"</td><td>"</td><td></td></tr>
<tr><td>Ø</td><td>ko- (infinitive)</td><td>"</td><td>"</td><td>"</td><td>-a</td></tr>
<tr><td>Ø</td><td>Ø</td><td>"</td><td>"</td><td>"</td><td>-a (imperative)</td></tr>
<tr><td>bo- (2pl)</td><td>Ø</td><td>"</td><td>"</td><td>"</td><td>-a (imperative)</td></tr>
</table>

A few notes to information that isn't specifically indicated in this chart:
* The verb root (0) must always be present, along with:
    * either the tense/aspect "-a" (imperative) (+2),
    * or the infinitive marker (-2) and the "-a" suffix (+2),
    * or at least one subject marker (-3) and one tense/aspect marker (+2)
* The extension (+1) and reflexive (-1) affixes are always optional.
* None of the subject markers (-3) may occur with the infinitive (-2).
* The future (-2) always combines only with tense/aspect "-a" (+2).