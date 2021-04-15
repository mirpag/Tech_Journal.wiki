## Creating an OU via powershell
The command for creating a new OU is `New-ADOrganizationalUnit`

## Deleting an OU via powershell (and any issues)
The command for deleting an OU is `Remove-ADOrganizationalUnit`

**If this command does not include a portion about passing through the 'ProtectedFromAccidentialDeletion' portion, you can potentially have a access denied error (depending on the OU settings)

## Moving Items to a new OU (via powershell or gui)
The command for moving items is `Move-ADObject`

Examples:

![image](https://user-images.githubusercontent.com/70721251/114804043-9794b200-9d6e-11eb-9d69-34232c551ffd.png)

## Searching the Event Log using Powershell
The command for obtaining an event log is `Get-EventLog`

You can specify instances, etc with tags:

-LogName

-InstanceId

![image](https://user-images.githubusercontent.com/70721251/114802966-9bbfd000-9d6c-11eb-8b7b-bfdd59515c24.png)

## References
1. https://www.manageengine.com/products/ad-manager/powershell/create-new-adorganizationalunit-using-powershell.html#:~:text=Steps%20to%20create%20a%20new,Execute%20the%20script%20in%20PowerShell.
1. https://adamtheautomator.com/get-eventlog/#:~:text=The%20Get%2DEventLog%20cmdlet%20is,events%20in%20that%20event%20log.
1. https://www.codetwo.com/kb/redirecting-users-to-specific-ou/
1. https://docs.microsoft.com/en-us/powershell/module/activedirectory/remove-adorganizationalunit?view=windowsserver2019-ps
1. https://social.technet.microsoft.com/Forums/ie/en-US/c3cd81e0-62ae-49ef-877a-a4d593a3c5ca/removeadorganizationalunit-access-is-denied?forum=winserverDS
1. https://www.itprotoday.com/windows-78/delete-protected-ou-using-powershell
1. https://petri.com/creating-active-directory-ous-powershell