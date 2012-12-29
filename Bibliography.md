The list of bibliographic references pertaining to parasim may be found in [references](https://github.com/sybila/parasim/blob/master/docs/bibliography.bib).

The concept of biological system's robustness is summarized in [Kitano 2007](http://www.nature.com/msb/journal/v3/n1/full/msb4100179.html). Parasim is based on behaviour-oriented robustness and its properties, most importatly on property robustness in a point of perturbation space corresponding to the property satisfiability in its neighbourhood. This is discussed thouroughly in [Fainekos 2009](http://www-verimag.imag.fr/~maler/Papers/sensiform.pdf).

For property specification, parasim uses _signal temporal logic_ defined in [Maler  2006](http://www-verimag.imag.fr/~maler/Papers/mitl.pdf). [Donzé 2010a](Robust satisfaction of temporal logic over real-valued signals) deals with robustness computation over formulae of this logic. Point sampling used in parasim is similar to sampling proposed in [Donzé 2007](http://www-verimag.imag.fr/~maler/Papers/sensireach.pdf).

## Related Tools
There are several tools for robustness computation. [Breach Toolbox](http://www.eecs.berkeley.edu/~donze/breach_page.html) (see [Donzé 2010b](Breach, A Toolbox for Verification and Parameter Synthesis of Hybrid Systems)) is the most similar to parasim, as parasim is built on the same theoretical basis. Another tool, which computes property-oriented robustness (in contrast to behaviour-oriented robustness), is [BIOCHAM](http://contraintes.inria.fr/BIOCHAM/) (see [Rizk2008](http://contraintes.inria.fr/~batt/publications/Rizk_et_al_CMSB08.pdf)).

## Employed Technology
Parasim is developed in Java language on [Java Standard Edition 7](http://docs.oracle.com/javase/7/docs/) platform. Its configuration is stored in [XML](http://www.w3.org/TR/2008/REC-xml-20081126/).
Models used in parasim are specified via [SBML](http://sbml.org/Main_Page) language (see Hucka 2003).

Parasim uses the [JSBML](http://sbml.org/Software/JSBML) library (see Drager 2011) to load models and [GNU Octave](http://www.gnu.org/software/octave/) to simulate trajectories during experiment analysis.

## Models