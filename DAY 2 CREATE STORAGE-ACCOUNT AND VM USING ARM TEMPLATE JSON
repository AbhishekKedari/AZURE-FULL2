
{
    "$schema" : "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion" : "1.0.0.0",
    "parameters" : {
        "storageAccountName" : {
            "type" : "string",
            "metadata" : {
                "description" : "The name of the storage account to create."
            }
        }


    },
    "variables" : {
        "storageAccountType" : "Standard_LRS"
    },

    "resources" : [
        {
            "name" : "[parameters('storageAccountName')]",
            "type" : "Microsoft.Storage/storageAccounts",
            "apiVersion" : "2023-01-01",
            "location" : "[resourceGroup().location]",
            "kind" : "StorageV2",
            "properties" : {
                "accountType" : "[variables('storageAccountType')]"

            },
            "sku" : {

                "name" : "[variables('storageAccountType')]"
            }
        }
    ],

    "outputs" :{}
}
  ### vs code terminal coommands ###
az group create --name myrg001 --location centralindia
az deployment group create --resource-group <resource group name> --template-file <file name>.json    


## Create VM ##
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",

    "parameters": {
        "vmName": {
            "type": "string",
            "defaultValue": "myLinuxVM"
        },
        "adminUsername": {
            "type": "string",
            "defaultValue": "azureuser"
        }
    },

    "resources": [
        {
            "type": "Microsoft.Compute/virtualMachines",
            "apiVersion": "2024-03-01",
            "name": "[parameters('vmName')]",
            "location": "[resourceGroup().location]",
            "properties": {
                "hardwareProfile": {
                    "vmSize": "Standard_B1s"
                },
                "storageProfile": {
                    "imageReference": {
                        "publisher": "Canonical",
                        "offer": "0001-com-ubuntu-server-jammy",
                        "sku": "22_04-lts-gen2",
                        "version": "latest"
                    },
                    "osDisk": {
                        "createOption": "FromImage"
                    }
                },
                "osProfile": {
                    "computerName": "[parameters('vmName')]",
                    "adminUsername": "[parameters('adminUsername')]",
                    "linuxConfiguration": {
                        "disablePasswordAuthentication": true,
                        "ssh": {
                            "publicKeys": [
                                {
                                    "path": "[format('/home/{0}/.ssh/authorized_keys', parameters('adminUsername'))]",
                                    "keyData": "[parameters('sshPublicKey')]"
                                }
                            ]
                        }
                    }
                }
            }
        }
    ]
}

Generate SSH key if you don't already have one:
ssh-keygen -t rsa -b 4096


1.Get your public key:
$publicKey = (Get-Content "$env:USERPROFILE\.ssh\id_rsa.pub" -Raw).Trim()


2. Deploy VM
az deployment group create --resource-group myrg001 --template-file vm-template.json --parameters sshPublicKey="$publicKey"


3. Check VM
az vm list --resource-group myrg001 --output table


