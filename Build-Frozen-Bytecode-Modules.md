### Premise
Python modules (.py) can be converted to "frozen bytecode" modules (.mpy) to save user application RAM in the micro:bit.  Frozen bytecode modules remain in the file system; they are never copied into RAM space for parsing or execution - they are executed from the file system.  A small performance hit (1% to 8%) is the only disadvantage of this method.

Here's some information to read up on this: http://docs.micropython.org/en/v1.9.2/pyboard/reference/constrained.html

### Build Frozen Bytecode (.mpy) Files from .py Modules

* Build the cross compiler, mp-cross, v1.9.2
  * See [[Cross Compiler Build]]
* Navigate to inside the folder containing source .py modules
* Convert .py to .mpy:
  * ```~<micropython/mpy-cross_path>/mpy-cross <module_name>.py```