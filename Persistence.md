## Persistence is no longer supported. Please use startup feature built into program instead.

> To uninstall persistence, simply run Remove Persistence.ps1.

Installing persistence will allow the program to run at startup as well anytime a user opens a text file. 

To setup persistence, edit Persistence.ps1, and replace ```"Keylogger"``` with your compiled directory for ```$strFileDir```. Be sure that Persistence.ps1 and your compiled dir are in the same directory.

> If the program cannot be run as an administrator, the program will add to startup for the current user.