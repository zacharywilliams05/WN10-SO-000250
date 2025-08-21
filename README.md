# WN10-SO-000250

<# 
.SYNOPSIS 
Script checks for, and creates if not existing, the ConsentPromptBehaviorAdmin key with a valude of 2 in HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System

.NOTES 
Author : Zachary Williams  
LinkedIn : [linkedin.com/in/zacharywilliams05/](https://linkedin.com/in/zacharywilliams05/)  
GitHub : [github.com/zacharywilliams05](https://github.com/zacharywilliams05)  
Date Created : 2025-08-21  
Last Modified : 2024-08-21  
Version : 1.0  
CVEs : N/A  
Plugin IDs : N/A  
STIG-ID : WN10-SO-000250

.TESTED ON 
Date(s) Tested :  
Tested By :  
Systems Tested :  
PowerShell Ver. :  

.USAGE 
PS C:> .\WN10-SO-000250.ps1 
#>

```powershell
# Define the registry path and value name
$registryPath = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
$valueName = "ConsentPromptBehaviorAdmin"
$desiredValue = 2

# Check if the registry key exists
if (-not (Test-Path $registryPath)) {
    # Create the registry key if it doesn't exist
    New-Item -Path $registryPath -Force
    Write-Host "Created registry key: $registryPath"
}

# Get the current value of the registry key
$currentValue = Get-ItemProperty -Path $registryPath -Name $valueName -ErrorAction SilentlyContinue

# Check if the value exists and if it is not equal to the desired value
if ($null -eq $currentValue) {
    # Set the value to the desired value if it doesn't exist
    Set-ItemProperty -Path $registryPath -Name $valueName -Value $desiredValue -Type DWord
    Write-Host "Set $valueName to $desiredValue"
} elseif ($currentValue.$valueName -ne $desiredValue) {
    # Change the value if it is not equal to the desired value
    Set-ItemProperty -Path $registryPath -Name $valueName -Value $desiredValue -Type DWord
    Write-Host "Changed $valueName from $($currentValue.$valueName) to $desiredValue"
} else {
    Write-Host "$valueName is already set to $desiredValue"
}
```
