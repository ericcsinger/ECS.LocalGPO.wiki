# Introduction:
As the name implies, Get-ECSLocalGPOUserRightAssignment is a function that retrieves all user right assignments.    

# Parameters:

## MergePolicy:
Merges and exports domain and local policy security settings.   

This parameter is optional

# Examples:

This is an example of getting non-merged policies

```Powershell
Get-ECSLocalGPOUserRightAssignment 
```

This is an example of getting merged policies

```Powershell
Get-ECSLocalGPOUserRightAssignment -mergepolicy
```

# Dependent functions:
* Convert-ECSAccountToSID
* Convert-ECSSIDToAccount

# Error handling:
Any failed lookup's will result in a failure in this command.  That also includes pulling existing permissions.  if you have orphaned ID's in the current assignment, you'll need to manually clean them up first.