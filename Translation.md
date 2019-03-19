The SBGN Palette (introduced in yEd since the 3.17.1 release) offers direct representation of the SBGN elements in the yEd Graph Editor format. 

### Table 1. SBGN PD elements and their representation in the yEd SBGN Palette

<table>
<tr><td><b>SBGN element</b></td><td><b>Representation in the yEd SBGN Palette</b></td><td><b>Encoding in the yEd GraphML format</b></td></tr>
<tr><td>compartment</td><td>the Compartment shape</td><td>y:GroupNode</td></tr>
<tr><td>complex</td><td>the Complex shape</td><td>com.yworks.sbgn.Complex</td></tr>
<tr><td>macromolecule</td><td>the Macromolecule shape</td><td>com.yworks.sbgn.Macromolecule</td></tr>
<tr><td>multimer simple chemical </td><td>the Simple Chemical Multimer shape</td><td rowspan="4">The multimer variants of the simple chemical, macromolecule, complex, nucleic acid feature classes are denoted using the  “com.yworks.sbgn.style.mcount” attribute attached to the main class.</td></tr>
<tr><td>multimer macromolecule </td><td>the Macromolecule Multimer shape</td></tr>
<tr><td>multimer complex </td><td>the Complex Multimer shape</td></tr>
<tr><td>multimer nucleic acid feature </td><td>the Nucleic Acid Feature shape</td></tr>
<tr><td>nucleic acid feature</td><td>the Nucleic Acid Feature shape</td><td>com.yworks.sbgn.NucleicAcidFeature</td></tr>
<tr><td>AND</td><td>the AND Operator shape</td><td rowspan="3">com.yworks.sbgn.Operator
The SBGN operator class is stored as the node label in yEd SBGN Palette.</td></tr>
<tr><td>NOT</td><td>the NOT Operator shape</td></tr>
<tr><td>OR</td><td>the OR Operator shape</td></tr>
<tr><td>omitted process</td><td>the Omitted Process shape</td><td>a regular process shape with double backslashes as its label</td></tr>
<tr><td>perturbing agent</td><td>the Perturbing Agent shape</td><td>com.yworks.sbgn.PerturbingAgent</td></tr>
<tr><td>phenotype</td><td>the Phenotype shape</td><td>com.yworks.sbgn.Phenotype</td></tr>
<tr><td>process</td><td>the Phenotype shape</td><td>com.yworks.sbgn.Phenotype</td></tr>
<tr><td>phenotype</td><td>the Process shape</td><td>com.yworks.sbgn.Process</td></tr>
<tr><td>simple chemical</td><td>the Simple Chemical shape</td><td>com.yworks.sbgn.SimpleChemical</td></tr>
<tr><td>source sink</td><td>the Source/Sink shape</td><td>com.yworks.sbgn.EmptySet</td></tr>
<tr><td>state variable</td><td>the State Variable shape</td><td>com.yworks.sbgn.StateVariable</td></tr>
<tr><td>submap</td><td>the Submap shape</td><td>com.yworks.sbgn.Submap</td></tr>
<tr><td>(left-oriented) tag </td><td>the (left-oriented) Tag shape</td><td>com.yworks.sbgn.Tag</td></tr>
<tr><td>(right-oriented) tag</td><td>the (right-oriented) Tag shape</td><td>com.yworks.sbgn.Tag with the com.yworks.sbgn.style.inverse attribute set to true</td></tr>
<tr><td>unit of information</td><td>the Unit of Information shape</td><td>com.yworks.sbgn.UnitOfInformation</td></tr>
<tr><td>unspecified entity</td><td>the Unspecified Entity</td><td>com.yworks.sbgn.UnspecifiedEntity</td></tr>
<tr><td>uncertain process</td><td>the Uncertain Process shape</td><td>a regular process shape with a question mark as its label</td></tr>
<tr><td>catalysis</td><td>the Catalysis edge</td><td>a line with the end equal to a white circle</td></tr>
<tr><td>consumption</td><td>the Consumption edge</td><td>a simple line</td></tr>
<tr><td>inhibition</td><td>the Inhibition edge</td><td>an line with the end equal to a T-shape</td></tr>
<tr><td>modulation</td><td>the Modulation edge</td><td>an arrow with the head equal to a white diamond</td></tr>
<tr><td>necessary stimulation</td><td>the Necessary Stimulation edge</td><td>an arrow with the head equal to a white delta and a bar </td></tr>
<tr><td>production</td><td>the Production edge</td><td>a regular arrow</td></tr>
<tr><td>stimulation</td><td>the Stimulation edge</td><td>an arrow with the head equal to a white delta </td></tr>
</table>

However, several SBGN elements do not have a specific correspondent in yEd SBGN Palette and we applied the following translation rules (also included in the [Limitations](https://github.com/sbgn/ySBGN/wiki/Limitations) page):
### Translation from SBGN to yEd GraphML:
* complex formation and dissociation (black dots and white dots) were transformed into the generic process.

