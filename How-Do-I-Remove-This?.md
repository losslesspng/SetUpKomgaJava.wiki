# If you're using the old NSSM version of this script
...it shipped with a scheduled task. Open Task Schedule and delete the task, though it only runs on demand so if you left it you should be fine. This script also installed things to C:\Utilities\Komga so you can delete that as well.

If it's running, stop the komga service. 

In an elevated command prompt (right click on CMD and run as administrator) use `sc.exe delete komga` (or komgaservice for the new script) to delete the service. 

If you need to remove Scoop (from the new script) you can run `scoop uninstall scoop` and it will remove itself. 

In your user folder, you will find a .komga folder that contains, among other things, the komga database. If you are no longer planning to use komga, you can delete the whole folder. 