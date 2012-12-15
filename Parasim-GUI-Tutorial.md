This page describes how to create a parasim project and perform some basic analysis. It does not include creating properties -- signal temporal logic formulae (see [Experiment File Format](https://github.com/sybila/parasim/wiki/Experiment-File-Format) for their definition) or creating model in SBML.

For the purposes of this tutorial we will re-analyse SIR model (included in [experiments](https://github.com/sybila/parasim/tree/master/experiments/SIR)). We will need:
* [SBML model](https://github.com/sybila/parasim/blob/master/experiments/SIR/sir.model.xml)
* ["outbreak" formula](https://github.com/sybila/parasim/blob/master/experiments/SIR/outbreak5.formula.xml)
* ["outbreak more than 50" formula](https://github.com/sybila/parasim/blob/master/experiments/SIR/outbreakM50.formula.xml)

## Create New Project
Execute parasim (for example using [`parasim-gui.sh`](https://github.com/sybila/parasim/blob/master/parasim-gui.sh) script). Two windows should appear:
* reduced project manager window (left) -- only toolbar and menu
* logger window (right) -- this one is unimportant right now

![_parasim after launch_](https://raw.github.com/sybila/parasim/master/docs/screenshots/project-manager/post-launch-small.png)

Open "new project" dialog either clicking on "new" button (with document icon), using menu ("Project -> New") or pressing "CTRL+N".

![("new project" dialog)](https://raw.github.com/sybila/parasim/master/docs/screenshots/tutorial/01-new.png)

In the upper file chooser dialog enter the parasim experiments folder. Then enter "SIR" folder, change file filter to "XML files" and choose the file `sir.model.xml`. Create a new empty folder and select it in the lower file chooser. Click "OK". After a moment, an empty project should open in the project manager window.

![(empty project)](https://raw.github.com/sybila/parasim/master/docs/screenshots/tutorial/02-empty.png)

To perform an analysis, it is necessary to import properties and create configurations

## Import Properties

## Create Simulation Configuration

## Create Perturbation Configuration

## Create Experiment

## Launch Experiment

## Review Results

## Create New Experiment

## Open Existing Project

## See Also
* [Parasim GUI](https://github.com/sybila/parasim/wiki/Parasim-GUI)
* [Experiment File Format](https://github.com/sybila/parasim/wiki/Experiment-File-Format)