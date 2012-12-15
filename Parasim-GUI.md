Parasim provides an alternate interface to experiments management (via file system and text editor) and analysis (see [Parasim CLI](https://github.com/sybila/parasim/wiki/Parasim-CLI)) in the form of swing application. This application has one very important feature: Experiments created using its project manager are fully compatible with parasim CLI, i.e. it is possible to create experiments using parasim GUI and execute them in batch using parasim CLI (note: reverse may not apply unless certain [naming and placement conventions](https://github.com/sybila/parasim/wiki/Project-structure) are maintained).

On unix-like operating systems parasim may be executed using the [`parasim-gui.sh`](https://github.com/sybila/parasim/blob/master/parasim-gui.sh) script (parasim has to be [built](https://github.com/sybila/parasim/wiki/Download-and-Install-Parasim)).

## Projects
For user convenience, experiments are aggregated into projects. A project comprises a single model and a collection of experiments, properties and configurations associated with this model. Parasim GUI may be used to manage and edit all project components, with two exceptions:
* **model** -- model file is asthe sumed to be the basis project and as such is presumed not to change during model analysis, therefore, it cannot be edited or managed by parasim GUI.
* **properties** -- properties (STL formulae) are too complex to be edited by this simple GUI, therefore, it is used only to manage (i.e. add, rename and delete) properties associated with parasim project.

In a file system, a project always constitues a directory.

**Note:** Parasim is not designed to edit model files, as there are several usable SBML editors. So far, model file may be edited (for its location see [naming and placement conventions](https://github.com/sybila/parasim/wiki/Project-structure)), however, parasim GUI does not adjust configuration after the model change, which may result in loss of project integrity when the number of variables (or parameters) is altered.

### Simulation configuration
Simulation configuration comprises settings which pertain to numeric simulation of the model, such as precision configuration. Generally, default settings should satisfy most needs, however, some tweaking may be necessary to obtain desired outcome. 

### Perturbation configuration
Perturbation configuration is directly connected to robustness analysis. It specifies which variables/parameters should be perturbed, and in which intervals.

### Experiment
Experiment is an executable analysis corresponding to experiment executed in [parasim CLI](https://github.com/sybila/parasim/wiki/Parasim-CLI). It constitutes of simulation configuration, perturbation configuration (see above), property, analysis settings (timeout and iteration limit). Additionaly, it may contain annotation, i.e. a short description of experiment.
* **iteration limit** -- limits precision of robustness analysis method. Generally, 10 should be more than sufficient.
* **timeout** -- when running simulation exceeds timeout, it terminates.

## Project Manager
Parasim GUI consists of project manager window and logger window. Logger window prints messages and keeps track of running simulation time. It is mostly non-interactive, as its main aim is to convey information to the user. Therefore, the key part of parasim gui is the project manager. Additionally, [projection plotter](https://github.com/sybila/parasim/wiki/Projection-Plotter) is displayed when an analysis finishes.

![(missing image)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/post-launch-small.png)

_parasim right after launching_

![(missing image)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/simulation-small.png)

_parasim with running simulation_

### Project Creation and Loading
After parasim is launched, only toolbar and menubar are visible in the project window. A project has to be created or loaded in order to display all manager components.

To **load** a project, its directory has to be specified. Loading dialog checks whether the selected directory contains model file.

To **create** a new project, a model file and an empty directory has to by specified. The alternate way is moving a model file to a new directory and then _open_ it (which, actually, is what project creator does).

### Configuration Management
A project consists of several types configurations: experiments, simulation configuration and perturbation configuration. There may be many instances of each configuration type, all of which are named. However, only one instance of each configuration type is displayed at a time.

Instances of one configuration type are managed via the name panel, which is located at the bottom of given configuration panel.

![(missing image)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/names.png)

_Configuration name panel (red frame) at the bottom of perturbation configuration panel._

The currently displayed (and edited) configuration is selected via the drop-down list. There also are several buttons to manage configurations.

<table>
<tr><td><b>new</b></td><td>Create a new unnamed configuration, which is identical to the selected configuration.</td></tr>
<tr><td><b>save/rename</b></th><td>When the current configuration is not named, save it as a named configuration. Otherwise, rename the current configuration.</td></tr>
<tr><td><b>remove</b></td><td>Remove current configuration.</td></tr>
<tr><td><b>use</b> (optional)</td><td>Experiment refers to a simulation and perturbation configuration. This button may be used to select this configuration for the current experiment (as an alternate method to drop-down list).</td></tr>
</table>

### Simulation configuration
Simulation configuration panel is located at the bottom left corner of the project manager window.

![(simulation configuration panel)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/simulations.png)

Field names are self-explanatory and default values are sufficient in most cases. There are, however, several peculiarities.

**Simulation start** and **simulation end** only affect what parts of simulation are displayed, simulation times are specified by used property.

**Time step** and **maximum relative error** affect the simulation precision. Lowering these values should make the simulation more precise while increasing analysis time.

The remaining values are specified for each model variable. **Maximum absolute error** need not be set in most cases. Minimum and maximum bounds on the variables limit "wild" behaviour of simulations -- when a trajectory exceeds this bounds, it is discarded.

### Perturbation configuration
Perturbation configuration panel is located at the bottom right corner of the project manager window.

![(perturbation configuration panel)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/perturbations.png)

Whether a variable or parameter is perturbed is set using checkboxes at the bottom of the panel. When it is not perturbed, default value is used. Perturbed variables/parameters are shown at the top of the panel. For each perturbed variable/parameter, interval over which they are perturbed must be set (robustness analysis algorithm will create as many samples as necessary in places where property satisfaction is uncertain).

**Note:** With additional perturbed variables/parameters the analysis time increases greatly. Furthermore, results are more difficult to interpret (with the exception of global robustness value). 

### Properties
Properties panel is located at the top right corner of the project manger window.

![(properties panel)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/properties.png)

<table>
<tr><td><b>Import</b></td><td>Import a new property from external file. This button will open an "import property" dialog.</td></tr>
<tr><td><b>Remove</b></td><td>Remove selected property from this project.</td></tr>
<tr><td><b>Rename</b></td><td>Change the name of selected property.</td></tr>
<tr><td><b>Use</b></td><td>Use the selected property in current experiment.</td></tr>
</table>

For user convenience, formula specifying a property is displayed as a tooltip when mouse pointer hovers over the property.

### Experiments
Experiments panel is located at the top left corner of the project manager window.

![(experiments panel)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/experiments.png)

The field names are self-explanatory. **Property**, **Simulation configuration** and **Perturbation configuration** fields refer to the other configurations included in the project. They may be selected via the drop-down list. The ">>" button shows the selected configuration in corresponding configuration panel.

The blank text area at the bottom of the panel contains experiment annotation -- a short description.

### Experiment Analysis
When current experiment (i.e. experiment shown in experiment panel) is complete, it may be launch using the **Launch Experiment** button in the toolbar. When existing experiment results are available, they may be displayed using **Show Last Results** button in the toolbar.

**Note:** When experiment configuration or associated perturbation or simulation configurations are changed, the saved results may no longer correspond to the experiment. Therefore, it should be analysed anew.

## See also
* [Plotter used to display results](https://github.com/sybila/parasim/wiki/Projection-Plotter)
* [Parasim GUI tutorial](https://github.com/sybila/parasim/wiki/Parasim-GUI-Tutorial)
* [Parasim CLI](https://github.com/sybila/parasim/wiki/Parasim-CLI)
* [Project structure](https://github.com/sybila/parasim/wiki/Project-structure)