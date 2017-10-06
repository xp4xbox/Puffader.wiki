To compile the program as a standalone executable you can use Py2Exe or cx_Freeze.

#### Py2Exe (recommended)
1. Install [Py2Exe](https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/).
2. Copy the [setup.py](https://github.com/xp4xbox/Puffader/blob/master/setup.py) file to your python directory.
3. Make sure the program is called Puffader.py in your python folder as well.
3. Run ```python setup.py```.

#### cx_Freeze
1. Install [pip](https://bootstrap.pypa.io/get-pip.py) if it is not already.
2. Install cx_Freeze via `pip install cx_freeze`.
3. Run `python cx_freeze_setup.py build`.