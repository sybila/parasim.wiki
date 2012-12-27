Parasim is a tool for robustness analysis. Given a SBML model, a property and perturbation set, it computes the robustness of model over the perturbation set with respect to the property. Perturbation set consists of intervals over model parameters and initial variable values. Properties are entered in the form of signal temporal logic formulae.

For more information about principles behind this tool see [Bibliography](https://github.com/sybila/parasim/wiki/bibliography).

![(Parasim GUI screenshot)](https://raw.github.com/sybila/parasim/master/docs/screenshots/parasim-small.png)

## Downloads

| Version     | Changelog    | Downloads      |
| ------      | ------       | ------         |
| 1.0.0.Final | [changelog] (https://github.com/sybila/parasim/issues?milestone=3&page=1&state=closed) | [Parasim CLI] (http://repository-sybila.forge.cloudbees.com/release/org/sybila/parasim/application/parasim-cli/1.0.0.Final/parasim-cli-1.0.0.Final-dist.jar), [Parasim GUI] (http://repository-sybila.forge.cloudbees.com/release/org/sybila/parasim/application/parasim-gui/1.0.0.Final/parasim-gui-1.0.0.Final-dist.jar) |
| 1.0.0.M4 | [changelog] (https://github.com/sybila/parasim/issues?milestone=6&page=1&state=closed) | [Parasim CLI] (http://repository-sybila.forge.cloudbees.com/release/org/sybila/parasim/application/parasim-cli/1.0.0.M4/parasim-cli-1.0.0.M4-dist.jar), [Parasim GUI] (http://repository-sybila.forge.cloudbees.com/release/org/sybila/parasim/application/parasim-gui/1.0.0.M4/parasim-gui-1.0.0.M4-dist.jar) |
| 1.0.0.M3 | [changelog] (https://github.com/sybila/parasim/issues?milestone=2&page=1&state=closed) | [Parasim CLI] (http://repository-sybila.forge.cloudbees.com/release/org/sybila/parasim/application/parasim-cli/1.0.0.M3/parasim-cli-1.0.0.M3-dist.jar) |

## For Users
* [Build and install parasim](https://github.com/sybila/parasim/wiki/Download-and-Install-Parasim)
* [Use parasim GUI](https://github.com/sybila/parasim/wiki/Parasim-GUI)
* [Learn to use parasim GUI](https://github.com/sybila/parasim/wiki/Parasim-GUI-Tutorial)
* [Browse analysis results using projection plotter](https://github.com/sybila/parasim/wiki/Projection-Plotter)

### Advanced Topics
* [Execute parasim from command line](https://github.com/sybila/parasim/wiki/Parasim-CLI)
* [Experiment file format](https://github.com/sybila/parasim/wiki/Experiment-File-Format)
* [Project naming and placement conventions](https://github.com/sybila/parasim/wiki/Project-structure)

## For Developers
* [Sybila repository](https://github.com/sybila/parasim/wiki/Sybila-Repository)
* [Build your own extension](https://github.com/sybila/parasim/wiki/New-Extension)
* [XML Import and Export](https://github.com/sybila/parasim/wiki/XML-Import-and-Export)

## Extensions

### Core Extensions

The most of these extensions are loaded before the manager starts (the `org.sybila.parasim.core.event.ManagerStarted` event is fired).

* [Descriptor Loader](https://github.com/sybila/parasim/wiki/Descriptor-Loader) provides automatized loading of configuration
* [Enrichment](https://github.com/sybila/parasim/wiki/Enrichment) provides an easy way to decorate your classes
* [Extension Loader](https://github.com/sybila/parasim/wiki/Extension-Loader) provides automatized loading of user defined extensions. 
* [Interceptors](https://github.com/sybila/parasim/wiki/Interceptors)
* [Lifecycle](https://github.com/sybila/parasim/wiki/Lifecycle)
* [Logging](https://github.com/sybila/parasim/wiki/Logging)
* <del>[Service Factory](https://github.com/sybila/parasim/wiki/Service-Factory) provides an easy way to inject instances to your objects</del>

### Extensions for Computation
 
 * [Computation Model](https://github.com/sybila/parasim/wiki/Computation-Model) provides an easy way to execute your algorithm concurrently.
 * [Density](https://github.com/sybila/parasim/wiki/Computation-Density-Extension)
 * [Execution](https://github.com/sybila/parasim/wiki/Computation-Execution-Extension)
 * [Lifecycle](https://github.com/sybila/parasim/wiki/Computation-Lifecycle-Extension)
 * [Simulation](https://github.com/sybila/parasim/wiki/Computation-Simulation-Extension)
 * [Verification](https://github.com/sybila/parasim/wiki/Computation-Verification-Extension)

### Extensions for Visualisation
* [Swing Plotter](https://github.com/sybila/parasim/wiki/Swing-Plotter)

### GUI extensions
* [Project Manager](https://github.com/sybila/parasim/wiki/Project-Manager-Extension)
* [Progress Logger](https://github.com/sybila/parasim/wiki/Progress-Logger-Extension) provides window displaying messages.

### Other Extensions
* [Performence](https://github.com/sybila/parasim/wiki/Performence)

![Parasim logo](https://raw.github.com/sybila/parasim/master/docs/images/parasim-text-small-2.png)