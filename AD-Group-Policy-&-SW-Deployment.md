For this lab I learned how to create and delete OUs as well as move objects around in them  in PowerShell.  
I also learned how to search the event log in PowerShell.

***
To Create an OU in PowerShell I used the command

`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=skyler,DC=local"`

***

To move wks01-skyler and the user skyler.oriordan from Test OU to Software Deploy I used the command

`Move-ADObject -Identity "CN=wks-skyler,OU=Test OU,DC=skyler,DC=local" -TargetPath "OU=Software Deploy,DC=skyler,DC=local"`

***

To delete Test OU I used the command
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=skyler,DC=local" -Recursive

***

To access the windows log in PowerShell I used the command

`Get-EventLog -LogName System -Source "Application Management Group Policy"`


