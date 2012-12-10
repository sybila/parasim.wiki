<h2>Description</h2>
This extensions provides graphical user interface to manage parasim projects. See also [parasim GUI manual](https://github.com/sybila/parasim/wiki/Parasim-GUI).

<h2>Maven dependency</h2>
Include in `pom.xml`:
```xml
<dependency>
    <groupId>org.sybila.parasim.extension</groupId>
    <artifactId>project-manager-simple</artifactId>
    <version>${parasim.version}</version>
</dependency>
```

<h2>Usage</h2>
This extension provides an instance of [`ProjectManager`](https://github.com/sybila/parasim/blob/master/extensions/project-manager-api/src/main/java/org/sybila/parasim/extension/projectmanager/api/ProjectManager.java), which represents the swing window.

For this window to work properly, an [`ExperimentListener`](https://github.com/sybila/parasim/blob/master/extensions/project-manager-api/src/main/java/org/sybila/parasim/extension/projectmanager/api/ExperimentListener.java) has to be registered. Methods of this listener are called whenever the user clicks "Launch Experiment" or "Show Results" button. **Note:** These methods are called in the Event Dispatcher thread. Use `SwingWorker`s for any time-consuming processes, such as simulation.

When the window closes, all `WindowListener`s are informed via `windowClosed` method.

For example of usage see parasim GUI's [`Main`](https://github.com/sybila/parasim/blob/master/applications/parasim-gui/src/main/java/org/sybila/parasim/application/gui/Main.java).