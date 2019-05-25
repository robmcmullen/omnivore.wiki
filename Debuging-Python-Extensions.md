When there is a problem in a compiled extension, debugging requires a debug build of both Python and wxPython.

## Compiling Python

```
cd /fast/src/Python3.6
mkdir build-debug
cd build-debug
CFLAGS=-fPIC ../configure --prefix=/fast/debug/py36 --with-pydebug
make -j10
make install
cp python-gdb.py /fast/debug/py36/share
cd /fast/debug/py36/bin
ln -s pip3 pip
ln -s python3.6 python
ln -s python3-config python-config
```

Notes:
* Without the Python being compiled with the `-fPIC` flag, I couldn't build extensions. The wxPython build failed with `relocation R_X86_64_PC32 against symbol XXXXXX`.
* Without all the symbolic links, the wxPython build found the system `python-config`

## Compiling wxPython

```
export PATH=/fast/debug/py36/bin:$PATH
pip install numpy pillow pathlib2
cd /fast/src/wxPython-4.0.6
python build.py --prefix=/fast/debug/py36 --python=/fast/debug/py36/bin/python3 --debug build
python build.py install
```
## Using GDB

There's some good example stuff on the [Gentoo Wiki](https://wiki.gentoo.org/wiki/Debugging_with_GDB)

Get python support in gdb with: `(gdb) source /fast/debug/py36/share/python-gdb.py`

GDB tips for hard-to-debug problems

* disable the disabling of address space randomization `(gdb) set disable-randomization off`
* debug using a core file: `ulimit -c unlimited`