# Lingala Verb Example

This example will guide you through the process involved in creating HunspellXML affixation rules for a simplified analysis of Lingala verbs.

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

### Schematic Chart with Flow Arrows
A more schematic version of this table might look like this:

<table>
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

















<svg
   xmlns:dc="http://purl.org/dc/elements/1.1/"
   xmlns:cc="http://creativecommons.org/ns#"
   xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
   xmlns:svg="http://www.w3.org/2000/svg"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   width="744.09448819"
   height="1052.3622047"
   id="svg2"
   version="1.1"
   inkscape:version="0.48.4 r9939"
   sodipodi:docname="New document 1">
  <defs
     id="defs4" />
  <sodipodi:namedview
     id="base"
     pagecolor="#ffffff"
     bordercolor="#666666"
     borderopacity="1.0"
     inkscape:pageopacity="0.0"
     inkscape:pageshadow="2"
     inkscape:zoom="0.35"
     inkscape:cx="-70.714286"
     inkscape:cy="520"
     inkscape:document-units="px"
     inkscape:current-layer="layer1"
     showgrid="false"
     inkscape:window-width="948"
     inkscape:window-height="694"
     inkscape:window-x="54"
     inkscape:window-y="54"
     inkscape:window-maximized="0" />
  <metadata
     id="metadata7">
    <rdf:RDF>
      <cc:Work
         rdf:about="">
        <dc:format>image/svg+xml</dc:format>
        <dc:type
           rdf:resource="http://purl.org/dc/dcmitype/StillImage" />
        <dc:title></dc:title>
      </cc:Work>
    </rdf:RDF>
  </metadata>
  <g
     inkscape:label="Layer 1"
     inkscape:groupmode="layer"
     id="layer1">
    <path
       sodipodi:type="arc"
       style="fill:#008000;fill-opacity:1;stroke:#1a1a1a;stroke-width:10;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-opacity:1;stroke-dasharray:none"
       id="path4869"
       sodipodi:cx="278.57144"
       sodipodi:cy="468.07648"
       sodipodi:rx="158.57143"
       sodipodi:ry="158.57143"
       d="m 437.14287,468.07648 a 158.57143,158.57143 0 1 1 -317.14285,0 158.57143,158.57143 0 1 1 317.14285,0 z" />
    <flowRoot
       xml:space="preserve"
       id="flowRoot4871"
       style="font-size:40px;font-style:normal;font-weight:normal;line-height:125%;letter-spacing:0px;word-spacing:0px;fill:#000000;fill-opacity:1;stroke:none;font-family:Sans"
       transform="translate(-51.428571,40)"><flowRegion
         id="flowRegion4873"><rect
           id="rect4875"
           width="322.85715"
           height="117.14285"
           x="214.28572"
           y="400.93362"
           style="line-height:125%" /></flowRegion><flowPara
         id="flowPara4877"
         style="font-size:60px;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;text-align:start;line-height:125%;writing-mode:lr-tb;text-anchor:start;font-family:Sans;-inkscape-font-specification:Sans">[Subject]</flowPara></flowRoot>  </g>
</svg>