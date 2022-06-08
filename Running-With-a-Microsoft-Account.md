If you are running Windows using a Microsoft Account, you may run into an issue at the end of the script where the service fails to run. 
It seems that in newer installs, Microsoft Accounts will let you authenticate with Windows Hello. To get around this, you can temporarily turn off Windows Hello and then run the script again. 

Navigate to Settings > Accounts > Sign In Options and change "Require Windows Hello Sign in" to off.
![image](https://user-images.githubusercontent.com/72284582/172646609-6546938a-1fc7-42dc-bdb3-b14727ffad71.png)

So far it seems like after the Komga service is running successfully, you are able to turn this option back on, if you wish. 