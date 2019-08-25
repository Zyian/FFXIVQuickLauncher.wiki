# How to set up phone OTP shortcuts
( [日本語版READMEはこちら](How-to-set-up-phone-shortcuts-jp) )

On the OTP input screen, it's possible to log in automatically by accessing the URL below with the IP of your computer and the OTP you want to use with your account
`http://[Your PC Address]:4646/ffxivlauncher/[one-time password]`

## Initial settings
When launching your game with OTP, make sure to allow XIVLauncher to communicate past your Windows firewall.

![firewall](https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/firewall.png)  

## Phone settings
### iOS
1. Install the [Shortcuts app](https://apps.apple.com/us/app/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88/id915249334 "Shortcuts app") on an iOS device.   
2. Open the [FFXIV Login shortcut](https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/otp_shortcuts/FFXIV%20Login.shortcut "FFXIV Login shortcut") in Safari and tap "Open in shortcuts".  
*If you open in Chrome or Firefox, you can not open in the shortcuts app.*

<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/setup_image_ios1_en.png" width="280"> 

3. Tap "Get Shortcut".

<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/setup_image_ios2_en.png" width="280">

4. Rewrite the part set as "0.0.0.0" of "Replace With" with your PC's IP address or PC name.
 
<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/setup_image_ios3_en.png" width="280">  

5. Tap "Done".  

#### How to Use
1. Start XIVLauncher on your PC and start the login process, either by clicking login or by autologin.
2. Open the "Square Enix Software Token" app.  
3. Long tap on the one-time password part and select "Share".

<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/howtouse_image_ios1_en.png" width="280">

4. Select "FFXIV Login" from "Shortcut application".

<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/howtouse_image_ios2_en.png" width="280">

<img src="https://raw.githubusercontent.com/goaaats/FFXIVQuickLauncher/master/images/howtouse_image_ios3_en.png" width="280">
 

### Android
1. Install the [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid) app
2. Hide all notifications for MacroDroid in your Android system settings(optional, but recommended)
3. Open MacroDroid, follow the initial setup
4. Tap "Templates" and "browse"
5. Tap the looking glass and search for "ffxiv"
6. Add the macro called "FFXIV OTP" by "goat" and replace the IP in the "HTTP GET" action with the IP of your computer
7. Go back to the main screen, tap Macros, hold the "FFXIV OTP" macro and select "Create home screen shortcut"

#### How to use