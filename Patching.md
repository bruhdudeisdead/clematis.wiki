You will need to find the package for your desired version, this guide will not get into that but it is somewhat easy.
# iOS
For iOS devices, you can either hex patch the app yourself, or use the tweak "VineRedirect" from [cydia.bag-xml.com](https://cydia.bag-xml.com/). This guide will cover the latter first.  
## VineRedirect
After installing VineRedirect, open Settings, scroll down to VineRedirect, and put in your API's URL.  
Be sure to **NOT** put a slash at the end.  
Then, open the app (or restart it if it's already open). You should be able to sign in or sign up now.
## Hex Patch
To hex patch the app, use either [HxD for Windows](https://mh-nexus.de/en/hxd/), [Hex Fiend for Mac](https://hexfiend.com/), or [HexEd.it in a browser](https://hexed.it/).  
Download the version of the app you want to patch, change the file extension from ".ipa" to ".zip". Extract it.  
The result may differ depending on the version. You may get a "Payload" folder, or you may get a folder with the name of the original file.  
Whatever the case, there will still be a Payload folder. Go into it, and go into "iphone.app" (or "Vine.app" if patching a later version).  
Look for the executable file "iphone" (or "Vine" if patching a later version), and open it in a hex editor.  
You will need to search & replace multiple URLs with your API URL.  
In versions 2.x.x or later, the protocol and domain separated from each other.  
**Important:** The new URL must not be longer or shorter than the original URL.

* https://api.vineapp.com
* https://media.vineapp.com

**For versions 2.x.x or later**

* api.vineapp.com
* media.vineapp.com
* config.vineapp.com

If you want the Explore page to work (only works on versions other than 1.4.8 and 2.x.x), replace "vine.co/explore/v(2/3)" with your URL.  
**Important**: If you are patching versions 2.x.x or later, you will need to disable or edit SSL pinning settings in order for the app to connect to your server.  
Though, this guide will not cover that. But I will say you may need to make a tweak that hooks into AFSecurityPolicy.  
Once done patching, save the file, and exit the "iphone.app" / "Vine.app" folder, then exit the "Payload" folder.  
Compress the "Payload" folder (or if the "Payload" folder was in a folder with other items, compress those too along with the "Payload" folder). If this is not done right, you will not be able to install it.  
Finally, change the file extension from ".zip" to ".ipa". You are now ready to install it to your device.  
# Android
For Android devices, you will need a computer with Java (and in PATH), [Apktool](https://apktool.org/docs/install/), and [uber-apk-signer](https://github.com/patrickfav/uber-apk-signer) installed.  
Download the version of the app you want to patch, go into the folder where it was downloaded, and run `apktool d (filename of the .apk)`.  
It will make a new folder with the dumped contents of the app. You will need to edit a file there.  
Go inside the folder, go to "res", and then "values", finally open the file "strings.xml" and go to the bottom.  
You will find several URLs you need to edit:  

* explore_url: vine.co/explore/v(2/3)
* vine_api: api.vineapp.com
* vine_config: config.vineapp.com
* vine_media_api: media.vineapp.com

If you are unable to find them with those names, try to look for the original URLs, if not, ignore them.  
Once finished editing the URLs, exit the app folder (go back to the folder you downloaded it in), and run `apktool b (app folder name)`.  
If needed, run `java -jar uber-apk-signer.jar --apks (.apk path)` to sign the .apk.  
You are now ready to install it to your device.
# Windows Phone
TBD