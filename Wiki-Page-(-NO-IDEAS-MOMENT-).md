First of all, thanks for choosing my script!

### How can you launch our script?

NOTE : You might have to disable Windows Defender for this to work!

* First of all, download all files from our [repository](https://github.com/teeotsa/windows-11-debloat).

* Then, extract **.zip** file to somewhere

* After that, find "**win11debloat.ps1**" from the folder you extracted before! Right click on it and select "**Run with PowerShell**". (Read note above)

### What to do when script won't launch?

Well, try to disable Windows Defender as said above or try to disable any 3rd party Antivirus Software (temporarily of course)

### How can I restore with Restore Point?

Simple! Press **Windows Key** + **R** on your keyboard and type in "**rstrui**"

### What does some of the tweaks do?

It's the most asked question I get :smile:

"Take Ownership" adds Context Menu item. It allows you to take file's premissions to your hand and delete it! Even system files!

### I found a bug, how can I report it?

Join my Discord Server of just create an issue. [Tutorial here on how to create an issue.](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue)

### Something broke for you and you can't fix/restore it?

Well, as i said above. You can use [Restore Point](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) to restore your settings and tweaks made to Windows.

### Known issues

Script might break certain features, and they're listed here with code to fix that issue!

* File Sharing Software

```powershell
[Array]@("workfolderssvc", "LanmanServer", "workfolderssvc") | ForEach-Object{
  Set-Service -Name $_ -StartupType Automatic -ErrorAction SilentlyContinue | Out-Null
  Start-Service -Name $_ -ErrorAction SilentlyContinue | Out-Null
}
```

* No Lock Screen Customization

```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Personalization" -Name "NoLockScreen" -ErrorAction SilentlyContinue
```