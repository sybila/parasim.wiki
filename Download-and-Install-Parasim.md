## Unix-like Operating Systems
Requirements:
* java (at least version 7)
* maven
* octave (simulation framework is based on octave)
* git (optional)

Download parasim from [github repository](https://github.com/sybila/parasim) (either as a zip or through read-only git access). Build parasim using [`build-all.sh`](https://github.com/sybila/parasim/blob/master/build-all.sh) script:
```
./build-all.sh install
```
 **Note:** Building of parasim does not require root privileges.

Afterwards, parasim may be launched using convenience scripts:
* [`parasim-gui.sh`](https://github.com/sybila/parasim/blob/master/parasim-gui.sh) for GUI session
* [`parasim-cli.sh`](https://github.com/sybila/parasim/blob/master/parasim-cli.sh) for CLI