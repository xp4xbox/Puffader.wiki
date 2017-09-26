#### NOTE:
* ##### After you configure to file, the program can be stopped by pressing ctrl-rshift-h.
* ##### Optionally the program may be ran as well as a .pyw file for debugging.
* ##### If you plan to send messages via email, be sure to [allow access for less secure apps](https://myaccount.google.com/lesssecureapps) in your gmail account.

To use Puffader, you must first configure the settings in the file. So open the file in any editor.

The only lines you have to pay attention to are `21-39`. Any variable which has prefix of "bln" Can be changed to either "True" or "False".

The first two lines configure you gmail and password if you prefer to send messages via email.
```
strEmailAc = "email@gmail.com"
strEmailPass = "pass"
```
The next 6 lines are for configuring sending messages via ftp instead of email. By default it is disabled but can be re-enabled by making "blnFTP" "True".
```
blnFTP = "False"
strFtpServer = ""
intFtpPort = 21
strFtpUser = ""
strFtpPass = ""
strFtpRemotePath = "/"
```
```intCharPerSend = 1100``` is used to configure how big you would like your log file to be before sending/storing it in characters. Default is roughly 100-200 words. This line will be ignored if you decide to send messages using timed intervals.

Theses lines below are used if you plan on sending/storing messages at timed intervals. To enable it, change blnUseTime to "True" and set strTimePerSend for however long you would like the interval to be in seconds.
```
blnUseTime = "False"
strTimePerSend = 120
```
This line ```blnStoreLocal = "False"``` can be simply set to True if you prefer to store logs locally rather than sending them. If you enable this, set ```strLogFile = ""``` to the path for your log file.
> NOTE: Be sure you choose a path that does not need admin access to write to. As well if you are running the program on more than one user, set a path that can be globally accessed such as c:/temp (be sure to use forward slashes for dirs).

The last line: ```blnBackRemove = "False"```, does exactly what the comment says, removes last key in log if user presses backspace. So if you prefer this to happen change the value from "False" to "True".