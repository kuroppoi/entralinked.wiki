# Troubleshooting Guide

## Entralinked won't start
If nothing happens when attempting to run Entralinked, make sure that the file association for `.jar` files is correct.
1) Try using [jarfix](https://johann.loefflmann.net/en/software/jarfix/index.html) and see if that resolves the issue.
2) Try running Entralinked by right clicking on `entralinked.jar`, then "Open with -> Choose another app -> More apps -> Look for another app on this PC" and then navigate to where you installed Java and select `javaw.exe`. Then check "Always use this app to open .jar files" and hit OK.
3) If that doesn't work, try uninstalling and reinstalling Java completely.
4) As a last resort, open up a Command Prompt in the folder where `entralinked.jar` is located, type in the command `java -jar entralinked.jar` and hit enter.\
This should start Entralinked.

## One or more servers failed to start
Scroll through the server console log and determine what the error is. Look for keywords such as error, exception etc.\
Take note of which server failed to start. This could be the HTTP server, DNS server or GameSpy server.\
If you're not sure about what the error is, feel free to open an [issue](https://github.com/kuroppoi/entralinked/issues) with the Entralinked log attached.

### Address already in use: bind
Make sure that no other programs are using the ports `80`, `53`, `443` and `29900`.\
If this happens on the DNS server, disable [Internet Connection Sharing](https://answers.microsoft.com/en-us/windows/forum/all/solved-unable-to-stop-internet-connection-sharing/b01e1ebc-4f9d-4bf6-8d15-37a782fa03ff).

## Error when using Game Sync
Take note of which error code you get and check below for potential solutions.

### 052110-x
A pesky error code.
1) Make sure that the primary DNS is configured correctly.
2) Make sure that your DS is connected to the same network as your device running Entralinked.
3) Make sure that a VPN or Virtual Machine isn't causing interference.
4) Make sure that the firewall allows Java to communicate on public/private networks.
5) Try to use a different network altogether, such as a mobile hotspot.

### 20100
The most common cause for this error is SSL not being initialized as a result of Entralinked not having read or write permissions.\
Make sure that `entralinked.jar` is in a location where it can read and write files.\
Alternatively, you can elevate the process by running it through an elevated Command Prompt.

### 60000 followed by 52200
You can resolve this issue very easily by choosing "Update PID" under the "Help" tab and following the steps there.\
Make sure to restart your game after doing this.\
![image](https://github.com/kuroppoi/entralinked/assets/68156848/89f1f00c-2745-4141-9059-53b1827047b5)\
If this does not resolve the issue, then you will have to erase the Nintendo WFC Configuration of your DS.\
The way this is achieved depends on the system used.\
On DS or DS Lite, you can do it from the main menu of the game.\
Note that for 3DS you will have to do it like this as well, but using a generation 4 game instead.\
![image](https://github.com/kuroppoi/entralinked/assets/68156848/18052165-2b95-48cc-aa61-9e521bdccab9)
![image](https://github.com/kuroppoi/entralinked/assets/68156848/c61fbdf2-db41-403f-8caf-9af79c4f95c6)
![image](https://github.com/kuroppoi/entralinked/assets/68156848/4ab4984f-dcd9-4c2e-8731-d7e717ef5b14)\
On DSi, you can do it through the System Settings.

## Oh.. you've reached the end
If your problem wasn't listed, or none of the solutions worked, please create an [issue](https://github.com/kuroppoi/entralinked/issues).\
Just make sure no duplicate issues already exist.
