# DAY 4 – Building Virtual Machines on Azure

## 1. What is an Azure Virtual Machine?
- An Azure VM is a virtual computer hosted in Microsoft Azure.
- It has CPU, RAM, storage, an operating system and network connectivity.
- We can create Linux or Windows VMs and run applications on them.

## 2. Plan Before Deployment
| Setting | Meaning |
|---|---|
| Subscription | Subscription that owns/bills the resources |
| Resource Group | Container for related Azure resources |
| VM name | Name of the virtual machine |
| Region | Geographical Azure location |
| Availability Zone | Separate physical datacenter location, if supported |
| Image | Operating system template |
| Size | vCPU, RAM and performance limits |
| Authentication | SSH key for Linux; commonly username/password for Windows |
| OS disk | Stores the operating system |
| Data disk | Extra storage for files and applications |
| VNet/Subnet | Private network and its smaller network range |
| Public IP | Internet-reachable address, if required |
| NSG | Rules controlling network traffic |

Remember: Image = OS; Size = CPU/RAM; Disk = storage; VNet = network; NSG = traffic rules.

## 3. Choose an Operating System (Image)
**Linux:** Ubuntu Server, Red Hat Enterprise Linux, Debian, SUSE.
**Windows:** Windows Server editions available in the Azure image list.
- Linux administration commonly uses SSH.
- Windows remote administration commonly uses RDP.
- Some Marketplace images include extra software/licensing charges. Review pricing.

## 4. Azure VM Sizes and Series (Instance Types)
A VM size determines vCPU, RAM and maximum network/disk performance.
| Series | Category | Common workloads |
|---|---|---|
| A | Entry-level | Basic or older/simple workloads |
| B | Burstable | Small websites, dev/test and labs |
| D | General purpose | Applications and common servers |
| E | Memory optimized | Databases and memory-heavy applications |
| F | Compute optimized | CPU-intensive processing |
| L | Storage optimized | High disk I/O workloads |
| M | Very large memory | Large in-memory enterprise workloads |
| N | GPU optimized | AI, machine learning and graphics |

Examples (availability varies by region and zone):
| Size | vCPU | RAM |
|---|---:|---:|
| Standard_B1s | 1 | 1 GiB |
| Standard_B2s | 2 | 4 GiB |
| Standard_D2s_v5 | 2 | 8 GiB |
| Standard_D4s_v5 | 4 | 16 GiB |
| Standard_E2s_v5 | 2 | 16 GiB |

Example size name: Standard_D2s_v5. D identifies the family, 2 indicates two vCPUs, and v5 is the family version. The suffix letters have family-specific meanings; check the selected size details.

## 5. Azure Managed Disk Types
Managed disks are Azure-managed virtual disks attached to VMs.
| Disk type | General characteristics | Typical use |
|---|---|---|
| Standard HDD | Lowest-cost, lower performance | Basic workloads and infrequently accessed data |
| Standard SSD | Better performance than HDD | Light workloads and development |
| Premium SSD | High performance | Production applications |
| Premium SSD v2 | Configurable high performance | Performance-sensitive workloads |
| Ultra Disk | Very high IOPS and low latency | Demanding database workloads |

Disk terms:
- OS Disk: contains the operating system.
- Data Disk: additional persistent storage for data or applications.
- Temporary Disk: local temporary storage; do not keep important data on it.
- IOPS: input/output operations per second.
- Throughput: amount of data transferred per second.
- Disk support depends on VM size, region and features. Check compatibility before deployment.

## 6. Regions and Availability Zones
**Region:** A geographical area where Azure operates datacenters, for example Central India, South India, East US or West Europe.
Choose a region based on user latency, data residency, service/VM availability and price.

**Availability Zone:** A physically separate datacenter location within a supported region, with independent power, cooling and networking.
- Zones help protect workloads from a datacenter-level failure.
- For high availability, deploy and configure redundant application resources across zones; selecting one zone alone does not make an application highly available.
- Not every region or VM size supports zones.

| Region | Availability Zone |
|---|---|
| Geographical Azure area | Separate physical location inside a supported region |
| Example: Central India | Example: Zone 1 |

The Resource Group's metadata location and the VM's deployment region can be different.

## 7. Pricing and Cost Estimation
VM costs depend on VM size, running hours, region, OS/software licensing, disks and additional services such as backup, monitoring and networking.

Example only: if compute costs $0.10/hour:
- 10 hours = 10 × $0.10 = $1.
- 30 days continuously = 24 × 30 × $0.10 = $72.

Actual prices vary. Disk and other resource charges may be additional. Estimate costs with the Azure Pricing Calculator: https://azure.microsoft.com/en-in/pricing/calculator/

Important billing facts:
- A VM stopped from inside its operating system may remain allocated, so compute charges can continue.
- Use Stop (deallocate) in Azure to release compute allocation. Managed disks and some other resources can still incur charges.
- Deleting a VM may leave disks, NICs or Public IP resources behind. Review what will be deleted.

## 8. Create a VM in Azure Portal – All Main Configuration Tabs
Open https://portal.azure.com → search Virtual Machines → Create → Azure virtual machine.

### A. Basics
| Field | Example / explanation |
|---|---|
| Subscription | Select your subscription |
| Resource Group | Select existing or Create new, e.g. myrg-day4 |
| Virtual machine name | myubuntu-vm |
| Region | Central India, if suitable and available |
| Availability options | Select a supported zone, or no infrastructure redundancy for a simple lab |
| Security type | Choose an option supported by the selected image and VM size |
| Image | Ubuntu Server |
| Architecture | Usually x64 for a standard lab, if offered |
| Size | Standard_B2s if available and suitable |
| Authentication | SSH public key for Linux |
| Username | azureuser (example) |
| SSH key | Generate new key pair or use your existing public key |

For Windows, choose a Windows Server image and configure the administrator username/password as prompted. Save any generated SSH private key securely; never share it or commit it to GitHub.

### B. Inbound Port Rules
- Linux: SSH uses TCP 22.
- Windows: RDP uses TCP 3389.
- Allow only the ports needed. Restrict the source to your trusted public IP where possible; avoid exposing SSH/RDP to the whole internet.

### C. Disks
- Choose the OS disk type, such as Standard SSD for a basic lab.
- Keep the default OS disk size unless the workload needs more.
- Add a data disk only if extra storage is required.
- Review delete-with-VM settings so you understand whether disks remain after VM deletion.

### D. Networking
| Field | Meaning / choice |
|---|---|
| Virtual network | Create a new VNet or select an existing one |
| Subnet | Select a subnet inside that VNet |
| Public IP | Create one only if direct internet access is required |
| NIC network security group | Basic or Advanced NSG configuration |
| Public inbound ports | Allow only required ports |

A VM can use a private IP without a Public IP. Private VMs can be accessed using approved private connectivity or management services.

### E. Management
- Boot diagnostics: helps investigate boot problems.
- Auto-shutdown: schedules shutdown; verify the VM is deallocated.
- Backup: enable when protection is required; may cost extra.
- Managed identity: lets the VM access supported Azure services without storing credentials in code.
- System-assigned identity follows the VM lifecycle; user-assigned identity is a separate reusable Azure resource.

### F. Monitoring
Review monitoring, diagnostics and alerts. Some monitoring features require extra setup and may incur charges.

### G. Advanced
May include VM extensions, cloud-init/custom data and other advanced settings. Leave defaults for a basic lab unless a task requires changes.

### H. Tags
Tags are key-value labels used to organize resources and help with reporting/cost management.
| Key | Value |
|---|---|
| Environment | Training |
| Owner | Student |
| Project | Azure-Day4 |

### I. Review + Create
1. Select Review + create.
2. Read validation errors and warnings.
3. Review the selected size, region, disks, networking and estimated price.
4. Select Create if validation succeeds.
5. Download the SSH private key if Azure prompts you, and store it securely.
6. Wait for deployment, then select Go to resource.

## 9. Connect to an Ubuntu VM using SSH
Copy the VM Public IP from Overview. In PowerShell, go to the folder containing your private key and run:

```powershell
ssh -i .\\myubuntu-key.pem azureuser@PUBLIC_IP
```

Replace PUBLIC_IP with your VM's actual address. Use the correct key filename and username.

After connecting:

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl status nginx
```

To view the Nginx page in a browser, add an inbound NSG rule for HTTP TCP port 80. Open only the ports required for the lab.

## 10. Common VM Deployment Problems
| Problem | Possible reason | What to check |
|---|---|---|
| SkuNotAvailable | Selected size unavailable in region/zone | Try another supported size, region or zone |
| Quota exceeded | Not enough regional vCPU quota | Check subscription quota; request an increase if needed |
| Region/service unavailable | Selected service or size not supported | Check regional availability |
| Zone deployment failure | Image/size does not support selected zone | Check zone compatibility or choose another option |
| SSH fails | Wrong key, username, IP or NSG rule | Check key, username, Public IP and TCP 22 access |
| RDP fails | RDP blocked or VM unreachable | Check VM status, address and TCP 3389 access |
| Name validation error | Name does not meet naming rules or uniqueness | Choose a valid name |
| Deployment validation error | Invalid or incompatible setting | Read the error details in Review + create |

SkuNotAvailable often means the chosen VM size is not currently available in that region or zone; it does not automatically mean the account is faulty.

## 11. Stop, Deallocate and Delete
**Stop (deallocate):** Releases compute allocation and stops normal VM compute charges. Disks and some other resources can still cost money.

**Delete VM:** Deletes the VM resource. Check whether its disks, NIC and Public IP are also being deleted; separate resources may remain.

**Delete Resource Group:** Deletes the group and its contained resources. Use only when the group was created for this lab and nothing in it is still needed.

Portal cleanup: Virtual Machines → select VM → Stop → confirm status is Stopped (deallocated). When finished with the lab, inspect the Resource Group and delete it only if safe.

## 12. Quick Revision
- VM = virtual computer in Azure.
- Image = operating system template.
- VM Size = CPU, RAM and performance limits.
- B-Series = burstable; D-Series = general purpose; E-Series = memory; F-Series = compute; L-Series = storage; N-Series = GPU.
- Managed Disk = virtual storage.
- OS Disk = operating system; Data Disk = additional data; Temporary Disk = non-persistent temporary storage.
- Region = geographical Azure area; Availability Zone = separate datacenter location within a supported region.
- VNet = private network; Subnet = smaller network; NSG = traffic rules.
- SSH = commonly used for Linux; RDP = commonly used for Windows.
- Deallocate = release VM compute allocation.

## 13. Day 4 Practical Lab – Ubuntu VM
Use these as example settings. Check your subscription's available sizes and estimated charges before deploying.
| Setting | Example value |
|---|---|
| Resource Group | myrg-day4 |
| VM Name | myubuntu-vm |
| Region | Central India, if available |
| Availability | No infrastructure redundancy for a simple lab, or a supported zone |
| Image | Ubuntu Server |
| Size | Standard_B2s, if available |
| Authentication | SSH public key |
| Username | azureuser |
| OS Disk | Standard SSD |
| VNet/Subnet | Create new lab VNet and subnet, or select existing |
| Public IP | Enabled only for direct SSH lab access |
| Inbound port | SSH 22, restricted to your public IP |
| Tags | Environment=Training |

Lab tasks:
1. Create the Resource Group and Ubuntu VM.
2. Review every configuration tab before deployment.
3. Download and securely store the SSH private key.
4. Connect using SSH.
5. Run apt update and install Nginx.
6. Check the Nginx service status.
7. Add an HTTP TCP 80 NSG rule if testing the website.
8. Stop and deallocate the VM after the lab.
9. Delete the Resource Group only after confirming that no needed resources are inside it.

## 14. Interview Questions
1. What is an Azure Virtual Machine?
2. What is the difference between an Image and a VM Size?
3. What are vCPU and RAM?
4. What are B-Series and D-Series VMs used for?
5. When would you choose E-Series or F-Series?
6. What are Azure Managed Disks?
7. What is the difference between OS Disk and Data Disk?
8. What is the difference between Standard SSD and Premium SSD?
9. What is an Azure Region?
10. What is an Availability Zone?
11. What are VNet and Subnet?
12. What is an NSG?
13. What is the difference between SSH and RDP?
14. What is the difference between Stop and Deallocate?
15. Why can charges continue after a VM is deallocated?
16. What causes a SkuNotAvailable error?

**End of Day 4 – Building Virtual Machines on Azure.**