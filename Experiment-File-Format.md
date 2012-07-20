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

This file contains an STL formula whose robustness is computed. It is an XML file which conforms to the following [XML schema](https://github.com/sybila/parasim/blob/master/model/verification/src/main/resources/stl_formula.xsd).

The formula itself is built inductively and enclosed in:
```xml
<formula xmlns="http://www.sybila.org/parasim/stl-formula">
    <!-- formula itself -->
</formula>
```

### Atomic Propositions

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