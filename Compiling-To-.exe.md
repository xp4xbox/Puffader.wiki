To compile the program as a standalone executable you can use Py2Exe or cx_Freeze.

1. **(Optional)** Add this code to Puffader.py `sys.stderr = None` after the import statements to ensure no errors will show. eg.

```
except ImportError:
    print("required pyhook, pywin32 and pyautogui")
    exit()

sys.stderr = None
```

#### Py2Exe (recommended)

1. Install [Py2Exe](https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/).
2. Copy the [setup.py](https://github.com/xp4xbox/Puffader/blob/master/setup.py) file to your python directory.
3. Make sure the program is called Puffader.py in your python folder as well.
3. Run ```python setup.py```.
4. You should then see the .exe in the dist folder.