#### After you configure to file, the keylogger can be run by double clicking the .py file and stopped by pressing ctrl-rshift-h.
#### NOTE: If you plan to send messages via email, be sure to [allow access for less secure apps](https://myaccount.google.com/lesssecureapps) in your gmail account.

To use Puffader, you must first configure the settings in the file. So right-click and open the file with idle or any other editor. 

The only lines you have to pay attention to is lines 12-27. Here is what it should look like when you first open the file:

```
strEmailAc = "email@gmail.com"
strEmailPass = "pass"

blnFTP = "False"  # if using ftp set this to True and configure the options below
strFtpServer = ""
intFtpPort = 21
strFtpUser = ""
strFtpPass = ""
strFtpRemotePath = "/"

intCharPerSend = 1000  # set num of chars before send log

blnUseTime = "False"  # if you prefer to use a timer to send logs, set this to True
strTimePerSend = 120  # set how often to send logs in seconds

blnBackRemove = "False"  # set this to True if you prefer the program removes the last key if the user types backspace
```
Its pretty self-explanatory what each variable is setup to to do, but here is some more detail. So the following lines are for setting you gmail username and password if you plan to send messages by email. 
```
strEmailAc = "email@gmail.com"
strEmailPass = "pass"
```
The next 6 lines are for configuring sending messages by ftp. By default it is disabled, so if you do not plan to send messages using this method, you can ignore theses lines. So to enable ftp, change blnFTP from "False", to "True" and set your ftp server, port (default 21), username, password and remote path (default is root). 
```
blnFTP = "False"
strFtpServer = ""
intFtpPort = 21
strFtpUser = ""
strFtpPass = ""
strFtpRemotePath = "/"
```
#### If you plan to set messages at timed interval you can ignore this next line.
The next line: ```intCharPerSend = 1000```. Is used to configure how big you would like your log file to be before sending it in characters. Default is 1000 characters, roughly 100-200 words. 

The next two lines are used if you plan on sending messages at timed intervals. By default it is disabled, but can be enabled by setting blnUseTime to "True". To change the time interval from default (2 min, 120 sec), set strTimePerSend for however long you would like the interval to be in seconds.
```
blnUseTime = "False"
strTimePerSend = 120 
```
The last line: ```blnBackRemove = "False"```, does exactly what the comment says, removes last key in log if user presses backspace. So if you prefer this to happen change the value from "False" to "True".