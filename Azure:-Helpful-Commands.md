# Azure: Helpful Commands

1. Command output list of all roles 

   `az role definition list`


1. To list all roles in Azure PowerShell, use Get-AzRoleDefinition.

   `Get-AzRoleDefinition | FT Name, Description`

1. When you have multiple subsctriptions you can use this command to place you in a specific subscription:

   `Get-AzSubscription -Subscriptionid "[SUBSCRIPTION_ID]" | Select-AzSubscription`

