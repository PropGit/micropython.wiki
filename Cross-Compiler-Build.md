### MicroPython Cross Compiler Build (mpy-cross)
(from instructions on https://github.com/micropython/micropython readme.md):

Clone repo and enter folder
```
cd Development/
mkdir micropython
cd micropython/
git clone https://github.com/micropython/micropython.git .
```

Change to v1.9.2 commit (where Damien's support for frozen modules was added)
```
git checkout --force v1.9.2
```

Switch to mpy-cross folder and build cross compiler
```
cd mpy-cross
make
```

Cross Compiler executable is now in mpy-cross folder; see it's help for more info
```
./mpy-cross -help
```