# DAY 3 – Azure Resource Manager (ARM) Deep Dive

## 1. What is Azure Resource Manager?

- ARM stands for Azure Resource Manager.
- It is the management layer of Azure.
- Whenever we create, update or delete an Azure resource, the request is handled through ARM.
- We can manage Azure using the Portal, Azure CLI, PowerShell, ARM Templates and Bicep.
- ARM checks the request, applies permissions and policies, and sends the request to the correct Resource Provider.

Example:

When we create a Virtual Machine:

1. We give the VM details using Portal, CLI or PowerShell.
2. The request goes to Azure Resource Manager.
3. ARM checks access and deployment requirements.
4. ARM sends the request to the Compute Resource Provider.
5. Azure creates the VM.

Remember:

ARM = Management layer of Azure.

## 2. Current ARM Architecture

The basic flow looks like this:

User
  |
  v
Azure Portal / CLI / PowerShell / ARM Template
  |
  v
Microsoft Entra ID (authentication)
  |
  v
Azure Resource Manager (ARM)
  |
  v
Resource Provider
  |
  v
Azure Resource (VM, Storage Account, VNet, etc.)

Important points:

- Microsoft Entra ID is used to sign in and authenticate the user.
- Azure RBAC checks what the user is allowed to do.
- Azure Policy can check whether the requested resource follows the organization's rules.
- ARM receives and manages resource requests.
- Resource Providers handle specific types of Azure resources.

This is a simplified view. Azure also uses other services for billing, monitoring, networking and infrastructure.

## 3. Azure Classic Model vs ARM Model

Azure had an older management model called Azure Service Management (ASM), commonly called the Classic model.

### Classic Model (ASM)

- Older Azure management model.
- Used the older Service Management APIs.
- Resources were managed using the older classic deployment approach.
- It is a legacy model and is not used for new modern deployments.

### ARM Model

- Modern Azure management model.
- Uses Azure Resource Manager.
- Supports Resource Groups and role-based access control (RBAC).
- Supports ARM Templates and Bicep for Infrastructure as Code.
- Allows resources to be managed through Portal, CLI and PowerShell.

### Main Difference

| Classic (ASM) | ARM |
|---|---|
| Older management model | Modern management model |
| Uses Service Management APIs | Uses Azure Resource Manager APIs |
| Does not use ARM Resource Groups | Organizes resources using Resource Groups |
| Legacy approach | Current approach for Azure deployments |
| Learn mainly for understanding older Azure environments | Learn and use for current Azure work |

Remember:

Classic = Old Azure management model.

ARM = Modern Azure management model.

For learning today, focus on ARM. You only need to understand Classic and its differences unless you work with an older environment.

## 4. Resource Groups

A Resource Group is a logical container that holds related Azure resources.

Example:

A Resource Group named `myrg001` can contain:

- Virtual Machine
- Storage Account
- Virtual Network
- Network Security Group
- Public IP Address

Why do we use Resource Groups?

- To organize related resources.
- To manage access using RBAC.
- To apply Azure Policy.
- To view and manage resources together.
- To delete a group of resources when the whole project is no longer needed.

Important:

- Every Azure resource belongs to a Resource Group.
- A Resource Group belongs to one subscription.
- Resources inside a Resource Group can be in different Azure regions.
- The Resource Group itself has a location for its metadata.
- Deleting a Resource Group can delete the resources inside it. Always check before deleting.

## 5. Azure Management Scopes

Azure has different levels where we can apply permissions and policies. These levels are called scopes.

The main scopes are:

1. Management Group
2. Subscription
3. Resource Group
4. Resource

Hierarchy:

Tenant (Microsoft Entra ID)
  |
  v
Management Group
  |
  v
Subscription
  |
  v
Resource Group
  |
  v
Resource

### Tenant

- Represents an organization's Microsoft Entra ID directory.
- Contains users, groups and application identities.
- Management groups and subscriptions are associated with a tenant.

### Management Group

- Used to organize multiple subscriptions.
- Helps apply policies and access settings across subscriptions.

### Subscription

- A boundary for billing and resource management.
- Contains Resource Groups.
- Resources are created under a subscription.

### Resource Group

- A logical container for related resources.
- Contains resources such as VMs, storage accounts and VNets.

### Resource

- The actual Azure service that we create.
- Examples: VM, Storage Account, VNet, NSG.

Remember:

Management Group = Manage multiple subscriptions.

Subscription = Billing and resource boundary.

Resource Group = Container for related resources.

Resource = Actual Azure service.

## 6. Working with Resource Groups using Azure CLI

Login:

```powershell
az login
```

Check the current subscription:

```powershell
az account show
```

List subscriptions:

```powershell
az account list --output table
```

Select a subscription:

```powershell
az account set --subscription "SUBSCRIPTION_ID"
```

Create a Resource Group:

```powershell
az group create --name myrg001 --location centralindia
```

List Resource Groups:

```powershell
az group list --output table
```

Show a Resource Group:

```powershell
az group show --name myrg001
```

Delete a Resource Group:

```powershell
az group delete --name myrg001
```

Be careful: deleting a Resource Group can delete all resources inside it.

## 7. Working with Resource Groups using Azure PowerShell

Login:

```powershell
Connect-AzAccount
```

Check the current context:

```powershell
Get-AzContext
```

List subscriptions:

```powershell
Get-AzSubscription
```

Select a subscription:

```powershell
Set-AzContext -SubscriptionId "SUBSCRIPTION_ID"
```

Create a Resource Group:

```powershell
New-AzResourceGroup -Name "myrg001" -Location "CentralIndia"
```

List Resource Groups:

```powershell
Get-AzResourceGroup
```

Show one Resource Group:

```powershell
Get-AzResourceGroup -Name "myrg001"
```

Delete a Resource Group:

```powershell
Remove-AzResourceGroup -Name "myrg001"
```

## 8. Deploying Resources using Azure CLI

We can deploy an ARM JSON template using Azure CLI.

First, create a Resource Group:

```powershell
az group create --name myrg001 --location centralindia
```

Then deploy the template:

```powershell
az deployment group create --resource-group myrg001 --template-file azuredeploy.json
```

If the template has a parameter named `storageAccountName`, we can pass its value:

```powershell
az deployment group create --resource-group myrg001 --template-file azuredeploy.json --parameters storageAccountName=mystorageaccount123
```

Here:

- `az deployment group create` = Starts a Resource Group deployment.
- `--resource-group` = Resource Group where the deployment will happen.
- `--template-file` = Path of the ARM JSON file.
- `--parameters` = Values passed to the template.

## 9. Deploying Resources using Azure PowerShell

First, create a Resource Group:

```powershell
New-AzResourceGroup -Name "myrg001" -Location "CentralIndia"
```

Deploy the ARM template:

```powershell
New-AzResourceGroupDeployment -ResourceGroupName "myrg001" -TemplateFile ".\azuredeploy.json"
```

Pass a parameter:

```powershell
New-AzResourceGroupDeployment -ResourceGroupName "myrg001" -TemplateFile ".\azuredeploy.json" -storageAccountName "mystorageaccount123"
```

Here:

- `New-AzResourceGroupDeployment` = Deploys an ARM template to a Resource Group.
- `-ResourceGroupName` = Target Resource Group.
- `-TemplateFile` = ARM template file path.
- `-storageAccountName` = Value for the template parameter.

The parameter name must match the parameter defined in the ARM template.

## 10. Resource Providers and Namespaces

A Resource Provider is an Azure service that handles a particular type of resource.

A namespace identifies the Resource Provider.

Examples:

| Namespace | Used for |
|---|---|
| Microsoft.Compute | Virtual Machines and disks |
| Microsoft.Storage | Storage Accounts |
| Microsoft.Network | VNets, subnets, NSGs, NICs and Public IPs |
| Microsoft.Web | App Service and web apps |
| Microsoft.KeyVault | Key Vault |

Example resource types:

- `Microsoft.Compute/virtualMachines`
- `Microsoft.Storage/storageAccounts`
- `Microsoft.Network/virtualNetworks`
- `Microsoft.Network/networkSecurityGroups`

How to understand the name:

`Microsoft.Compute/virtualMachines`

- `Microsoft.Compute` = Resource Provider namespace.
- `virtualMachines` = Resource type.

### Compute – Microsoft.Compute

Used for compute resources, such as:

- Virtual Machines
- VM extensions
- Disk-related resources

Example:

`Microsoft.Compute/virtualMachines`

### Storage – Microsoft.Storage

Used for storage resources, such as:

- Storage Accounts
- Blob containers and other storage data services

Example:

`Microsoft.Storage/storageAccounts`

### Network – Microsoft.Network

Used for networking resources, such as:

- Virtual Networks (VNet)
- Subnets
- Network Security Groups (NSG)
- Network Interfaces (NIC)
- Public IP Addresses
- Load Balancers

Example:

`Microsoft.Network/virtualNetworks`

## 11. Checking and Registering Resource Providers

Some Resource Providers may need to be registered in a subscription before you can deploy their resource types.

Using Azure CLI:

List providers:

```powershell
az provider list --output table
```

Check one provider:

```powershell
az provider show --namespace Microsoft.Compute --output table
```

Register a provider:

```powershell
az provider register --namespace Microsoft.Compute
```

Using Azure PowerShell:

List providers:

```powershell
Get-AzResourceProvider
```

Check a provider:

```powershell
Get-AzResourceProvider -ProviderNamespace Microsoft.Compute
```

Register a provider:

```powershell
Register-AzResourceProvider -ProviderNamespace Microsoft.Compute
```

Registration is done at the subscription level. You usually do not need to register every provider manually; Azure may register a provider when a resource type is first used, depending on the service and permissions.

## 12. Important Points to Remember

- ARM is the management layer of Azure.
- Microsoft Entra ID handles authentication.
- Azure RBAC controls who can perform actions.
- Resource Providers handle specific Azure resource types.
- Resource Groups organize related resources.
- Management Groups can contain multiple subscriptions.
- A Subscription contains Resource Groups.
- A Resource Group contains resources.
- Azure CLI commands start with `az`.
- Azure PowerShell uses cmdlets such as `Get-AzResourceGroup`.
- ARM templates are JSON files used to define deployments.
- `Microsoft.Compute` = Compute.
- `Microsoft.Storage` = Storage.
- `Microsoft.Network` = Networking.

## Quick Revision

ARM = Azure management layer.

Classic = Older Azure management model (ASM).

Resource Group = Container for related resources.

Scope = Level where permissions and policies can apply.

Microsoft.Compute = VM and compute resources.

Microsoft.Storage = Storage resources.

Microsoft.Network = Networking resources.

Azure CLI = `az` commands.

Azure PowerShell = `Az` PowerShell cmdlets.
