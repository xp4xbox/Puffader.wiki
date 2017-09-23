To compile the program as a standalone executable you can use py2exe (recommended) or PyInstaller.

#### py2exe (requires python 3.4)
1. Run ```pip install py2exe``` to install it
2. Copy the _cpyHook.pyd and cpyHook.py files from ```c:\PythonXX\Lib\site-packages\pyHook``` to ```c:\PythonXX\Lib\site-packages```.
3. Run ```build_exe Puffader.py```

#### PyInstaller
1. Run ```pip install pyinstaller``` to install it.
2. Run ```pyinstaller Puffader.py --windowed```