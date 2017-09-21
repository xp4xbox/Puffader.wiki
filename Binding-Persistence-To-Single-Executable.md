To bind persistence and the keylogger to a single executable follow the steps below:

1. Remove theses lines persistence.ps1 unless you are using NoAdmin version.
```
If (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator"))
{
    Start-Process powershell.exe -Verb RunAs -ArgumentList ('-WindowStyle Hidden -noprofile -file "{0}" -elevated' -f ($myinvocation.MyCommand.Definition))
    exit
}
```
2. Add this line to the end of the file ```Start-Process $strFileName```.
3. Download the [ps1 to exe converter](http://www.f2ko.de/en/p2e.php).
4. Run the portable version and open Persistence.ps1
5. Set visibility to "Invisible application", Working Directory to "Temporary Directory", Temporary Files to "Delete on exit". And check "overwrite existing files" and "add administrator manifest" (unless using NoAdmin) under Miscellaneous.
6. Click "Include" and add the compiled keylogger.
7. Click "Compile".

![alt text](https://i.imgur.com/oZrNgC2.png)
