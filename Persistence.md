Installing persistence will allow the program to run at startup as well anytime a user opens a text file. So to setup persistence, edit Persistence.ps1, and replace "file.exe" with your compiled file name in the file ```$strFileName = "file.exe"```.

Save the file, and right-click "run with powershell" Persistence.ps1 in the same directory as the program.

To uninstall persistence, simply run Remove Persistence.ps1.