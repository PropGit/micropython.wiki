### Build Frozen Bytecode (.mpy) Files from .py Modules

* Build the cross compiler, mp-cross, v1.9.2
  * See [[Cross Compiler Build]]
* Navigate to inside the folder containing source .py modules
* Convert .py to .mpy:
  * ```~<micropython/mpy-cross_path>/mpy-cross <module_name>.py```