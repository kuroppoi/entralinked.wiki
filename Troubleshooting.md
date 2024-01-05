# Troubleshooting Guide

## Entralinked won't start
If nothing happens when attempting to run Entralinked, make sure that the file association for `.jar` files is correct.
1) Try using [jarfix](https://johann.loefflmann.net/en/software/jarfix/index.html) and see if that resolves the issue.
2) Try running Entralinked by right clicking on `entralinked.jar`, then "Open with -> Choose another app -> More apps -> Look for another app on this PC" and then navigate to where you installed Java and select `javaw.exe`. Then check "Always use this app to open .jar files" and hit OK.
3) If that doesn't work, try uninstalling and reinstalling Java completely.
4) As a last resort, open up a Command Prompt in the folder where `entralinked.jar` is located, type in the command `java -jar entralinked.jar` and hit enter.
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
An extremely annoying error code. You're unfortunate to have gotten this!\
First, go through this checklist to narrow down the cause:
1) Make sure that the primary DNS is configured correctly.
2) Make sure that your DS is connected to the same network as your device running Entralinked.
3) Make sure that a VPN or Virtual Machine isn't causing interference.
4) Try to use a different network altogether, such as a mobile hotspot.

If it's none of those things, then it's most likely a firewall problem.\
Make sure that the firewall isn't blocking Java or any of the ports `53`, `80`, `443` or `29900`.\
On Windows, use the search function to look for `Allow an app through Windows Firewall` and allow everything containing Java.\
If that doesn't work, you may have to manually allow them by creating (or deleting blocking rules if there are any) inbound and outbound rules using the `Windows Defender Firewall with Advanced Security` panel.\
If you're not afraid of anything then you could also temporarily disable the firewall while using the program. Just don't forget to turn it back on.

### 13212 (Maintenance)
You likely have other connections configured on your DS.\
Delete them.\
If this is not the case, set your secondary DNS to `0.0.0.0` by deleting the connection and recreating it.

### 20100
The most common cause for this error is SSL not being initialized as a result of Entralinked not having read or write permissions.\
Make sure that `entralinked.jar` is in a location where it can read and write files.\
Alternatively, you can elevate the process by running it through an elevated Command Prompt.

### 60000 (followed by 52200 or similar codes on subsequent attempts)
Congrats! If you get this error code, then everything else is working as intended! This is the final stretch, so hold on just a bit longer!\
You can resolve this issue very easily by choosing "Update PID" under the "Help" tab and following the steps there.\
Make sure to restart your game after doing this.\
If you do not know where to find your Wi-Fi Connection ID, here's how:
- **On DS/DS Lite:** Pokémon Save File Select Screen -> Nintendo WFC Settings -> Options -> System Information
- **On DSi:** System Settings -> Internet -> Options -> System Information
- **On 3DS:** System Settings -> Internet Settings -> Nintendo DS Connections -> Options -> System Information

![image](https://github.com/kuroppoi/entralinked/assets/68156848/89f1f00c-2745-4141-9059-53b1827047b5)

## Oh.. you've reached the end
If your problem wasn't listed, or none of the solutions worked, please create an [issue](https://github.com/kuroppoi/entralinked/issues).\
Just make sure no duplicate issues already exist.
