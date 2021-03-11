### Script to install CheckMK Agent

### CheckMK Agent Installation
Write-Host -ForegroundColor Green "Installation CheckMK Agent"
Start-Process msiexec.exe -Wait -ArgumentList '/I C:\install\check-mk-agent.msi /quiet /qn /norestart'

### Create/activate firewall rules
# CheckMK Agent Rule
Write-Host -ForegroundColor Green "Create firewall rule CheckMK Agent"
New-NetFirewallRule -Name check_mk -DisplayName "Check_MK Agent" -Enabled True -Direction Inbound -Profile Domain,Private,Public -Protocol TCP -LocalPort 6556 -Program "%ProgramFiles(x86)%\checkmk\service\check_mk_agent.exe"

### Allow ICMPv4 and enable for all profiles
Write-Host -ForegroundColor Green "Enable ICMPv4 in Windows Firewall"
Get-NetFirewallRule -Name FPS-ICMP4-ERQ-In | Enable-NetFirewallRule
Set-NetFirewallRule -name FPS-ICMP4-ERQ-In -Profile Domain,Private,Public
# Ende
Write-Host -ForegroundColor Green "Installation completed"