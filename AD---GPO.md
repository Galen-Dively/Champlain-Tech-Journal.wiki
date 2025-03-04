This Journal goes over creating a new OU, adding objects to a new ou using powershell, creating group policies to deploy software

## 1. Creating an Organizational Unit (OU) via PowerShell
To create an Organizational Unit (OU) in Active Directory via PowerShell, you can use the `New-ADOrganizationalUnit` cmdlet:

~~~powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=galen,DC=local"
~~~

This command creates an OU named `Software Deploy` in the `galen.local` domain.

## 2. Deleting an Organizational Unit (OU) via PowerShell (and Any Issues)
To delete an OU via PowerShell, use the `Remove-ADOrganizationalUnit` cmdlet:

~~~powershell
Remove-ADOrganizationalUnit -Identity "OU=Test,DC=galen,DC=local"
~~~

## 3. Moving Items to a New OU (via PowerShell)
You can move objects (such as users or computers) to a new OU using the `Move-ADObject` cmdlet. Here’s an example for moving a user:

~~~powershell
Move-ADObject -Identity "CN=galen.dively,OU=Users,DC=galen,DC=local" -TargetPath "OU=Software Deploy,DC=galen,DC=local"
~~~

### Example for Moving a Computer:
~~~powershell
Move-ADObject -Identity "CN=wks01-galen,OU=Computers,DC=galen,DC=local" -TargetPath "OU=Software Deploy,DC=galen,DC=local"
~~~

## 4. Searching the Event Log Using PowerShell
To search the event log for a specific event related to **Group Policy** or **Application Management**, you can use the following PowerShell command:

~~~powershell
Get-WinEvent -LogName System | Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -like "*PuTTY*installed*" }
~~~

This command filters the **System** log for events where the source is **Application Management Group Policy** and the message contains "PuTTY installed". If this doesn't work due to an issue with the `Source`, you can modify it by using `ProviderName` instead of `Source`.

For more precise filtering, you can also use `-FilterHashtable`:

~~~powershell
Get-WinEvent -LogName System -FilterHashtable @{ProviderName="Application Management Group Policy"; Message="*PuTTY*installed*"}
~~~
