# DAY 3 – Azure CLI and Azure PowerShell

## 1. Azure management tools

Azure resources can be managed in different ways:

- **Azure Portal:** Graphical interface (GUI).
- **Azure CLI:** Command-line tool that uses commands beginning with `az`.
- **Azure PowerShell:** PowerShell module that uses cmdlets such as `Get-AzResourceGroup`.
- **ARM templates / Bicep:** Infrastructure as Code (IaC) tools for repeatable deployments.

All these tools send resource-management requests to **Azure Resource Manager (ARM)**.

## 2. Azure CLI vs Azure PowerShell

| Azure CLI | Azure PowerShell |
|---|---|
| Commands start with `az` | Cmdlets commonly use Verb-AzNoun |
| Example: `az group list` | Example: `Get-AzResourceGroup` |
| Works in PowerShell, Command Prompt, Bash, and other supported shells | Runs in PowerShell |
| Common in cross-platform scripts and automation | Useful for PowerShell automation and object-based pipelines |

Both tools can create, view, update, and delete Azure resources.

## 3. Install Azure CLI on Windows

1. Open the official Microsoft installation guide:
   https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows
2. Download and run the 64-bit MSI installer.
3. Close and reopen your terminal.
4. Check the installation:

```powershell
az version
```

### Sign in with Azure CLI

```powershell
az login
```

A browser window opens. Sign in with your Azure account.

Useful account commands:

```powershell
az account show
az account list --output table
az account set --subscription "SUBSCRIPTION_ID"
az logout
```

- `az account show`: shows the active account and subscription.
- `az account list --output table`: lists subscriptions.
- `az account set`: selects the subscription to use.
- `az logout`: signs out.

## 4. Install Azure PowerShell on Windows

Open **PowerShell** and run:

```powershell
Install-Module -Name Az -Repository PSGallery -Scope CurrentUser -Force
```

Check whether the module is installed:

```powershell
Get-Module -Name Az -ListAvailable
```

Official Microsoft guide:
https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows

### Sign in with Azure PowerShell

```powershell
Connect-AzAccount
```

Useful account commands:

```powershell
Get-AzContext
Get-AzSubscription
Set-AzContext -SubscriptionId "SUBSCRIPTION_ID"
Disconnect-AzAccount
```

- `Get-AzContext`: displays the current Azure context.
- `Get-AzSubscription`: lists available subscriptions.
- `Set-AzContext`: selects the subscription.
- `Disconnect-AzAccount`: signs out.

## 5. Important Azure CLI commands

### Resource Groups

A Resource Group is a logical container for Azure resources.

```powershell
az group list --output table
az group create --name myrg --location centralindia
az group show --name myrg
az group delete --name myrg
```

### Virtual Machines

```powershell
az vm list --output table
az vm create --resource-group myrg --name myvm --image Ubuntu2204 --admin-username azureuser
az vm show --resource-group myrg --name myvm
az vm start --resource-group myrg --name myvm
az vm stop --resource-group myrg --name myvm
az vm restart --resource-group myrg --name myvm
az vm deallocate --resource-group myrg --name myvm
az vm list-ip-addresses --resource-group myrg --name myvm
az vm resize --resource-group myrg --name myvm --size Standard_B2s
az vm delete --resource-group myrg --name myvm
```

Note: VM creation options depend on your subscription, region, image, and authentication method. For Linux VMs, configure SSH authentication or provide the required password option as appropriate.

### Storage Accounts

```powershell
az storage account list --output table
az storage account create --name mystorageaccount123 --resource-group myrg --location centralindia --sku Standard_LRS
az storage account show --name mystorageaccount123 --resource-group myrg
az storage account update --name mystorageaccount123 --resource-group myrg --https-only true
az storage account delete --name mystorageaccount123 --resource-group myrg
```

Storage account names must be globally unique and follow Azure naming rules.

### Networking

```powershell
az network vnet list --output table
az network vnet create --resource-group myrg --name myvnet --address-prefix 10.0.0.0/16 --subnet-name mysubnet --subnet-prefix 10.0.1.0/24
az network vnet show --resource-group myrg --name myvnet
az network vnet subnet list --resource-group myrg --vnet-name myvnet --output table

az network nsg list --output table
az network nsg create --resource-group myrg --name mynsg

az network public-ip list --output table
az network nic list --output table
```

### Deploy an ARM template

```powershell
az deployment group create --resource-group myrg --template-file azuredeploy.json
```

View deployment history:

```powershell
az deployment group list --resource-group myrg --output table
az deployment group show --resource-group myrg --name DEPLOYMENT_NAME
```

Deleting a deployment record removes deployment history; it does **not** delete the resources created by that deployment.

### CLI help

```powershell
az --help
az group --help
az vm --help
az find "az vm"
az configure
```

## 6. Important Azure PowerShell commands

PowerShell cmdlets commonly follow this pattern:

`Verb-AzNoun`

Examples:
- `Get-AzResourceGroup` – retrieve resource groups.
- `New-AzResourceGroup` – create a resource group.
- `Set-AzResourceGroup` – update resource group properties.
- `Remove-AzResourceGroup` – delete a resource group.

### Resource Groups

```powershell
Get-AzResourceGroup
New-AzResourceGroup -Name "myrg" -Location "CentralIndia"
Get-AzResourceGroup -Name "myrg"
Set-AzResourceGroup -Name "myrg" -Tag @{Environment="Learning"}
Remove-AzResourceGroup -Name "myrg"
```

### Virtual Machines

```powershell
Get-AzVM
Get-AzVM -ResourceGroupName "myrg" -Name "myvm"
Start-AzVM -ResourceGroupName "myrg" -Name "myvm"
Stop-AzVM -ResourceGroupName "myrg" -Name "myvm"
Restart-AzVM -ResourceGroupName "myrg" -Name "myvm"
Remove-AzVM -ResourceGroupName "myrg" -Name "myvm"
```

Creating a VM with PowerShell often requires a VM configuration object and related networking, disk, and authentication settings. Use `New-AzVM` with the appropriate configuration for your lab rather than assuming one short command fits every VM.

To change a VM's configuration, retrieve and modify its VM object, then apply the change with the relevant update cmdlet (commonly `Update-AzVM`). Some settings have dedicated cmdlets.

### Storage Accounts

```powershell
Get-AzStorageAccount
New-AzStorageAccount -ResourceGroupName "myrg" -Name "mystorageaccount123" -Location "CentralIndia" -SkuName "Standard_LRS" -Kind "StorageV2"
Set-AzStorageAccount -ResourceGroupName "myrg" -Name "mystorageaccount123" -EnableHttpsTrafficOnly $true
Remove-AzStorageAccount -ResourceGroupName "myrg" -Name "mystorageaccount123"
```

### Networking

```powershell
Get-AzVirtualNetwork
Get-AzNetworkSecurityGroup
Get-AzPublicIpAddress
Get-AzNetworkInterface
```

Creating or changing a VNet, NSG, public IP, or NIC requires the appropriate configuration object and parameters. Use help examples for the exact resource configuration.

### ARM template deployment

```powershell
New-AzResourceGroupDeployment -ResourceGroupName "myrg" -TemplateFile ".\azuredeploy.json"
Get-AzResourceGroupDeployment -ResourceGroupName "myrg"
Get-AzResourceGroupDeploymentOperation -ResourceGroupName "myrg" -DeploymentName "DEPLOYMENT_NAME"
Remove-AzResourceGroupDeployment -ResourceGroupName "myrg" -Name "DEPLOYMENT_NAME"
```

Removing a deployment record does not remove the deployed Azure resources.

## 7. Understanding common PowerShell verbs

| Verb | Meaning | Example |
|---|---|---|
| Get | Retrieve or view information | `Get-AzVM` |
| New | Create a new resource | `New-AzResourceGroup` |
| Set | Modify or configure an existing object/resource | `Set-AzResourceGroup` |
| Update | Apply changes to a resource | `Update-AzVM` |
| Remove | Delete a resource | `Remove-AzVM` |
| Start | Start a resource | `Start-AzVM` |
| Stop | Stop a resource | `Stop-AzVM` |
| Restart | Restart a resource | `Restart-AzVM` |

**Remember:** Get generally reads information; New creates; Set/Update changes; Remove deletes. The exact effect depends on the cmdlet.

## 8. How to discover commands instead of memorizing everything

You do not need to memorize every Azure command. Learn the command patterns and understand what each command does.

PowerShell help:

```powershell
Get-Command -Module Az.Compute
Get-Command *AzVM*
Get-Help Get-AzVM
Get-Help Get-AzVM -Examples
```

Azure CLI help:

```powershell
az vm --help
az vm create --help
az find "virtual machine"
```

## 9. Cost and safety reminders

- Listing and viewing resources is generally free, but some operations and related services may incur charges.
- Running VMs, managed disks, public IP addresses, storage, and other resources can cost money.
- Stopping a VM from inside its operating system may leave it allocated. Deallocating it releases compute allocation, but attached disks and some other resources can still incur charges.
- Deleting a VM does not necessarily delete every related resource. Check disks, NICs, public IPs, and other resources before assuming everything has been removed.
- Check your Azure Cost Management page and pricing before creating resources.

## 10. Official documentation

- Azure CLI installation: https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows
- Azure CLI reference: https://learn.microsoft.com/en-us/cli/azure/
- Azure PowerShell installation: https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows
- Azure PowerShell reference: https://learn.microsoft.com/en-us/powershell/azure/

---

**Learning tip:** Practice the same task with both tools. For example, create a Resource Group with `az group create`, then learn the PowerShell equivalent `New-AzResourceGroup`. Focus on understanding the task, required parameters, and command pattern—not memorizing every command.
