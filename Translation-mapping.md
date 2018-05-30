
Most of the SBGN elements have corerspondents into the yEd GraphML, based on the SBGN pallete. For example,
there are:
* com.yworks.sbgn.SimpleChemical to represent the simple chemicals in SBGN;
* com.yworks.sbgn.Process for the SBGN processes;
* com.yworks.sbgn.Complex for the SBGN complexes;
* com.yworks.sbgn.Macromolecule for the SBGN macromolecule;
* com.yworks.sbgn.StateVariable for the SBGN state variables;
* com.yworks.sbgn.UnspecifiedEntity for the SBGN unspecified entities;
* com.yworks.sbgn.Tag for the SBGN tags;
* com.yworks.sbgn.StateVariable for the SBGN state variables;
* com.yworks.sbgn.Operator for the SBGN operators.

However, several SBGN elements do not have a specific corerspondent in yEd and we applied the following translation rules (also included in the [Limitations](https://github.com/eisbm/ySBGN/wiki/Limitations) page):
### Translation from SBGN to yEd GraphML:
* complex formation and dissociation (black dots and white dots) were transformed into the generic process.

