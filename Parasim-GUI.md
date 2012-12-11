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
Perturbation configuration is directly connected to robustness analysis. It specifies which variables/parameters should be perturbed, in which intervals and how may samples should be used for initial iteration.

### Experiment
Experiment is an executable analysis corresponding to experiment executed in [parasim CLI](https://github.com/sybila/parasim/wiki/Parasim-CLI). It constitutes of simulation configuration, perturbation configuration (see above), property, analysis settings (timeout and iteration limit). Additionaly, it may contain annotation, i.e. a short description of experiment.
* **iteration limit** -- limits precision of robustness analysis method. Generally, 10 should be more than sufficient.
* **timeout** -- when running simulation exceeds timeout, it terminates.

## Project Manager
Parasim GUI consists of project manager window and logger window. Logger window prints messages and keeps track of running simulation time. It is mostly non-interactive, as its main aim is to convey information to the user. Therefore, the key part of parasim gui is the project manager. Additionally, [projection plotter](https://github.com/sybila/parasim/wiki/Projection-Plotter) is displayed when an analysis finishes.

![(missing image)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/post-launch-small.png)

<i>parasim right after launching</i>

![(missing image)](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/simulation-small.png)

<i>parasim with running simulation</i>

### Project Creation and Loading
After parasim is launched, only toolbar and menubar are visible in the project window. A project has to be created or loaded in order to display all manager components.

