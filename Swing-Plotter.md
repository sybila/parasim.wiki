## Description
This extension provides a simple means of plotting a result of verification processs.

## Maven dependency
Include in `pom.xml`.
```xml
<dependency>
    <groupId>org.sybila.parasim.extension</groupId>
    <artifactId>visualisation-plot-impl</artifactId>
    <version>${parasim.version}</version>
</dependency>
```

## Usage
This extensions provides two classes: [`PlotterFactory`](https://github.com/sybila/parasim/blob/master/extensions/visualisation-plot-api/src/main/java/org/sybila/parasim/visualisation/plot/api/PlotterFactory.java), which generates [`Plotter`](https://github.com/sybila/parasim/blob/master/extensions/visualisation-plot-api/src/main/java/org/sybila/parasim/visualisation/plot/api/Plotter.java) for individual verification results (as of [`VerificationResult`](https://github.com/sybila/parasim/blob/master/extensions/visualisation-plot-api/src/main/java/org/sybila/parasim/visualisation/plot/api/PlotterFactory.java) class). The key method is `Plotter.plot` which creates a window containing plotted result. This window runs in an independent thread, which terminates when the window is closed.

To create a plotter, you need a [`VerificationResult`](https://github.com/sybila/parasim/blob/master/model/verification/src/main/java/org/sybila/parasim/model/verification/result/VerificationResult.java) and a [`PointVariableMapping`](https://github.com/sybila/parasim/blob/master/model/ode/src/main/java/org/sybila/parasim/model/ode/PointVariableMapping.java), which may be obtained from [`OdeSystem`](https://github.com/sybila/parasim/blob/master/model/ode/src/main/java/org/sybila/parasim/model/ode/OdeSystem.java).

```java
import org.sybila.parasim.core.Manager;
import org.sybila.parasim.core.annotations.Any;
import org.sybila.parasim.model.ode.OdeVariableMapping
import org.sybila.parasim.model.ode.PointVariableMapping;
import org.sybila.parasim.model.verification.result.VerificationResult;
import org.sybila.parasim.visualisation.plot.api.PlotterFactory;
import org.sybila.parasim.visualisation.plot.api.Plotter;

/* ... */

public static void plotResult(Manager manager, VerificationResult result, OdeSystem system) {
    PointVariableMapping mapping = new OdeVariableMapping(system); //get variable mapping from ODE system
    PlotterFactory factory = manager.resolve(PlotterFactory.class, Any.class, manager.getRootContext);
    Plotter plotter = factory.getPlotter(result, mapping);
    plotter.plot();
}
```

Instead of using the `Any` annotation to obtain `PlotterFactory`, another two annotations may be used:
* `org.sybila.parasim.visualisation.plot.api.annotations.Strict` which only plots points which are a result of verification.
* `org.sybila.parasim.visualisation.plot.api.annotations.Filling` which tries to fill blank points according to robustness of their neighbourhood.

## Configuration

| Property | Type | Meaning |
| ------ | ------ | ------ |
| plotterWindowWidth | int | Width of plotter window |
| plotterWindowHeight | int | Height of plotter window |
| statusFontSize | int | Font size of status bar |
| statusDecimalDigits | int | Number of decimal digits shown in status bar |
| showGuides | boolean | Whether to show guides connecting mouse pointer in plot with rules |
| guidesColor | Color | Color of guides (see above) |
| pointColorValid | Color | Color of valid points (positive robustness) |
| pointColorInvalid | Color | Color of invalid points (negative robustness) |
| pointRadius | float | Size of points |
||||
| flatDimensionPadding | float | Amount of padding received by a flat dimension |
| minimumDifference | float | Minimal discernable difference between two floats |
| ruleWidth | int | Width of vertical rule |
| ruleHeight | int | Height of horizontal rule |
| ruleTickSpacing | int | Spacing between ticks on a rule |
| ruleTickRatio | int | Number of spaces between big ticks |
| ruleBigTick | int | Length of big tick |
| ruleSmallTick | int | Length of small tick |
| ruleDecimalDigits | int | Number of decimal digits displayed in labels |