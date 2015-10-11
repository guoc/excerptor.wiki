Excerpted from https://github.com/norio-nomura/EasySIMBL/issues/26#issuecomment-117028426

> 1. Disable SIP: enter Recovery OS, run `csrutil disable` and reboot.
> 2. Run following on terminal for installing SIMBL-0.9.9 at `/System/Library/ScriptingAdditions/`

>     `sudo installer -verbose -pkg Downloads/SIMBL-0.9.9/SIMBL-0.9.9.pkg -target /`
>     `sudo rm -rf /System/Library/ScriptingAdditions/SIMBL.osax`
>     `sudo mv /Library/ScriptingAdditions/SIMBL.osax /System/Library/ScriptingAdditions/`
>     `sudo cp -p /System/Library/ScriptingAdditions/SIMBL.osax/Contents/Resources/SIMBL\Agent.app/Contents/Resources/net.culater.SIMBL.Agent.plist /System/Library/LaunchAgents/`
>     `sudo sed -e "s/Library/System\/Library/" -i "" /System/Library/LaunchAgents/net.culater.SIMBL.Agent.plist`

> 3. Enable SIP: enter Recovery OS, run `csrutil enable` and reboot.

> After above steps, 
> Plugins placed at `/Library/Application Support/SIMBL/Plugins` will be loaded by SIMBL.