SIMBL is required to make Excerptor working.

Follow these steps below to install SIMBL.

Excerpted and modified from https://github.com/norio-nomura/EasySIMBL/issues/26#issuecomment-117028426

> 1. Disable [SIP](https://en.wikipedia.org/wiki/System_Integrity_Protection)

>   1.1 To start your computer from Recovery, restart your Mac and hold down the Command and R keys at startup. -- [OS X: About OS X Recovery](https://support.apple.com/en-au/HT201314)

>   1.2 Launch Terminal ("Utilities" in menu bar), run `csrutil disable`

>   1.3 Reboot

> 2. Download [SIMBL](http://www.culater.net/dl/files/SIMBL-0.9.9.zip) in Downloads folder and unzip it. Run following on terminal for installing SIMBL-0.9.9 at `/System/Library/ScriptingAdditions/`
>   ```
>   sudo installer -verbose -pkg Downloads/SIMBL-0.9.9/SIMBL-0.9.9.pkg -target /
>   sudo rm -rf /System/Library/ScriptingAdditions/SIMBL.osax
>   sudo mv /Library/ScriptingAdditions/SIMBL.osax /System/Library/ScriptingAdditions/
>   sudo cp -p >   /System/Library/ScriptingAdditions/SIMBL.osax/Contents/Resources/SIMBL\Agent.app/Contents/Resources/net.culater.SIMBL.Agent.plist /System/Library/LaunchAgents/
>   sudo sed -e "s/Library/System\/Library/" -i "" /System/Library/LaunchAgents/net.culater.SIMBL.Agent.plist
>   ```

> 3. Enable SIP: enter Recovery OS, run `csrutil enable` and reboot.

> After above steps, 
> Plugins placed at `/Library/Application Support/SIMBL/Plugins` will be loaded by SIMBL.