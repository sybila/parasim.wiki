For example experiments see the [experiments](https://github.com/sybila/parasim/tree/master/experiments) directory.

## Main Experiment File

This file contains path to all files constituting an experiment and other settings. Paths are always considered relative to the experiment file.

`experiment.properties`:

    sbml.file=<path>
    stl.file=<path>
    space.initial.file=<path>
    space.simulation.file=<path>
    simulation.precision.file=<path>
    density.sampling.file=<path>
    result.output.file=<path>
    timeout=<number of milliseconds>

## STL Formula File

This file contains an STL formula whose robustness is computed. It is an XML file which conforms to the following [XML schema](https://github.com/sybila/parasim/blob/master/model/verification/src/main/resources/stl_formula.xsd). In the main experiment file it is referred to as `stl.file`.

The formula itself is built inductively and enclosed in:
```xml
<formula xmlns="http://www.sybila.org/parasim/stl-formula">
    <!-- formula itself -->
</formula>
```

### Atomic Propositions
Atomic propostitions are linear conditions over model variables in the format
`C1*X1+...+Cn*Xn>B` where `C1`,...,`Cn`,`B` are real constants and `X1`,...,`Xn` are model variables (as defined in SBML file). Such atomic proposition is encoded:
```xml
<predicate>
    <variable multiplier="C1"><!-- X1 name --></variable>
    <!-- ... --> 
    <variable multiplier="Cn"><!-- Xn name --></variable>
    <greater/>
    <value><!-- B --></value>
</predicate>
```

In addition to `>` (`<greater/>`), `=` (`<equals/>`) and `<` (`<lesser/>`) relations are allowed.

### Boolean Operators
* **and**
```xml
<and>
    <!-- formula -->
    <!-- formula -->
</and>
```
* **or**
```xml
<or>
    <!-- formula -->
    <!-- formula -->
</or>
```
* **not**
```xml
<not>
    <!-- formula -->
</not>
```

### Temporal Operators
STL does not allow Next operator. Furthemore, each temporal operator has a time interval (note that only closed interval are allowed):
```xml
<interval>
    <lower type="closed"><!-- lower bound --></lower>
    <upper type="closed"><!-- upper bound --></upper>
</interval>
```
* **until**
```xml
<until>
    <!-- interval -->
    <!-- formula: initial condition -->
    <!-- formula: release -->
</until>
```
* **globally**
```xml
<globally>
    <!-- interval -->
    <!-- formula -->
</globally>
```
* **future**
```xml
<future>
    <!-- interval -->
    <!-- formula -->
</future>
```

## Space File
Space file defines a multi-dimensional space. There are two space files referred to in the main experiment file:
* `space.initial.file`
* `space.simulation.file`

Both have the same format -- XML conforming to the following [schema](https://github.com/sybila/parasim/blob/master/model/space/src/main/resources/space.xsd).

Each space is defined as a product of real (floating point) intervals (i.e. it is bounded in each dimension). The resulting format is:
```xml
<space xmlns="http://www.sybila.org/parasim/space">
    <dimension min="lower bound" max="upper bound"/>
    <!-- another dimensions -->
</space>
```

## Result File
This file contains result of verification executed by parasim. It is referred to as `result.output.file` in the main experiment file, it is an XML file conforming to the following [schema](https://github.com/sybila/parasim/blob/master/model/verification/src/main/resources/verification_result.xsd).

A result consists of individual points whose robustness was computed. Each point has its coordinates (in all dimensions) and robustness value. The resulting format is:
```xml
<result xmlns="http://www.sybila.org/parasim/verification-result">
    <point>
        <dim><!-- coordinate in the first dimension --></dim>
        <!-- coordinates in another dimensions -->
        <robustness><!-- robustness value --></robusntess>
    </point>
    <!-- another points>
</result>
```