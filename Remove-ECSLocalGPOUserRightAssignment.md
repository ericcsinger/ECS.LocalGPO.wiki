# Introduction:
As the name implies, Remove-ECSLocalGPOUserRightAssignment is a function that takes the a SID, or friendly account name, and removes it from a desired user right assignment.  

# Parameters:

## Identity:
This parameter can accept values account names as either a UPN, NTAccount or SID.  When using a SID, it must be in the format of s-1-5-21-etc.   

This parameter support pipeline input as well as multi-value objects.

This parameter will work for both Active Directory and local PC account resolution.

## SecEditName:
This parameter is used to determine the given user right you want to modify.  The list of secedit names can easily be found by using the accompanying Show-ECSLocalGPOAvailableUserRightAssignments function, which lists the friendly name to secedit name.

This function will utilize the Show-ECSLocalGPOAvailableUserRightAssignments to confirm that the value you've entered is valid.


# Examples:

This is an example of adding a single account.

```Powershell
Remove-ECSLocalGPOUserRightAssignment -Identity "esinger" -SecEditName SeTimeZonePrivilege 
```

This example uses an array of objects

```Powershell
$AllSIDS = Get-content c:\AllSIDS.txt
Remove-ECSLocalGPOUserRightAssignment -Identity $AllSIDS -SecEditName SeTimeZonePrivilege 
```

This example uses is from a pipeline

```Powershell
Get-content c:\AllSIDS.txt | Remove-ECSLocalGPOUserRightAssignment -SecEditName SeTimeZonePrivilege 
```

# Dependent functions:
* Get-ECSLocalGPOUserRightAssignment
* Show-ECSLocalGPOAvailableUserRightAssignments
* Convert-ECSAccountToSID
* Convert-ECSSIDToAccount

# Error handling:
Any failed lookup's will result in a failure in this command.  That also includes pulling existing permissions.  if you have orphaned ID's in the current assignment, you'll need to manually clean them up first.