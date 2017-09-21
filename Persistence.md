Installing persistence will allow the program to run at startup as well anytime a user opens a text file. So to setup persistence, edit Persistence.ps1, and replace "file.exe" with your compiled file name in the file ```$strFileName = "file.exe"```.

Save the file, and right-click "run with powershell" Persistence.ps1 in the same directory as the program.

To uninstall persistence, simply run Remove Persistence.ps1.

#### If you do not have admin privileges on the target computer, instead use PersistenceNoAdmin.ps1 and Remove PersistenceNoAdmin.ps1. 
##### This is not recommended as the program will only run for one user and not the entire computer. And text files will not be hooked.