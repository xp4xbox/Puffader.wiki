To compile the program as a standalone executable you can use py2exe (recommended) or PyInstaller.

#### py2exe
1. Install [py2exe](https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/).
2. Create a new python file called setup.py and paste in the following code:
```
from distutils.core import setup
import py2exe
setup(windows=['Puffader.py'])
```
3. Run ```python setup.py py2exe```

#### PyInstaller
1. Download and install [pip](https://bootstrap.pypa.io/get-pip.py) if its not already.
1. Run ```pip install pyinstaller``` to install it.
2. Run ```pyinstaller Puffader.py --windowed```