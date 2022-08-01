# How to launch the script ? 

Well, there are many ways of launching it. I'll show the easiest ones.

Once you have downloaded the zip file, un-zip it somewhere.

### Launching the script with the batch script

My project includes "[Launch.bat](https://github.com/teeotsa/windows-11-debloat/blob/new/Launch.bat)" which is used to launch the script. Just, run it with Administrator privileges.

![launch_1](https://user-images.githubusercontent.com/78772453/182136360-3bd89a5d-ae85-4fb0-b549-731aabdf47c1.png)
 
### Launching the script from PowerShell itself

A bit pointless way, for sure. 

For this to work, run PowerShell as Administrator! Then, locate to the folder our script is with Set-Location cmdlet. Once you're there, just type in ``.\src\main.ps1``

Example : 

```powershell

# Path is C:\Users\User\Desktop\windows-11-debloat-new

Set-Location -Path "C:\Users\User\Desktop\windows-11-debloat-new"

.\src\main.ps1

```

![launch_2](https://user-images.githubusercontent.com/78772453/182137177-2b4ec9f1-7479-46fd-9549-0ec43557b409.png)

