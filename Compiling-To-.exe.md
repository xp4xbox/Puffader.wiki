### Please refrain from compiling as .exe for the time being. #4

To compile the program as a standalone executable which is required if you plan on using persistence or run it on any other computer, you can use PyInstaller. So if so, follow the steps below.

1. Run ```pip install pyinstaller``` to install it.
2. Run ```pyinstaller Puffader.py --onefile --windowed```