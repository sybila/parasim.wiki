On unix-like operation systes parasim may be executed from command line using the [`parasim-cli.sh`](https://github.com/sybila/parasim/blob/master/parasim-cli.sh) script after [building it](https://github.com/sybila/parasim/wiki/Download-and-Install-Parasim).

## Command Line Options
* `-v`, `--version` Print parasim version and exits.
* `-h`, `--help` Print command line (condensed) options and exits.

* `-c <file>`, `--confing <file>` Specify parasim configuration file (other than default).
* `-e <file>`, `--experiment <file>` (**mandatory**) Specify file containing experiment specification ([see experiment file format](https://github.com/sybila/parasim/wiki/Experiment-File-Format)).
* `-r`, `--result` Do not execute experiment, only print result contained in file specified by experiment file (see above). **Note:** This will result in error when the result file is not present.