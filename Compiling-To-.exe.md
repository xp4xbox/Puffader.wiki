>NOTE: Never scan compiled .exe's with Virus Total, NoDistribute or any other online public scan sites.

To compile the program as a standalone executable you can use Py2Exe.

1. **(Optional)** Add this code to Puffader.py `sys.stderr = None` after the import statements to ensure no errors will show. eg.

```
import smtplib, time, os, threading, sys, subprocess, pythoncom, pyHook, pyautogui
import win32console, win32gui, win32event, win32api, winerror, win32clipboard
from sys import exit; from urllib2 import urlopen; from shutil import copyfile
from email.MIMEMultipart import MIMEMultipart; from email.MIMEImage import MIMEImage; from _winreg import *
from pyHook import GetKeyState, HookConstants

sys.stderr = None
```

#### Py2Exe

1. Copy the [setup.py](https://github.com/xp4xbox/Puffader/blob/master/setup.py) file to your python directory.
2. Make sure the program is called Puffader.py in your python folder as well.
3. Run ```python setup.py```.
4. You should then see the .exe in the dist folder.