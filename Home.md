This guide explains how to identify and match Nutanix SCSI target IDs with their corresponding Windows volume letters/labels and target IDs. Note: Nutanix and Windows target IDs are not always identical.

* * *

1\. Retrieve Disk Information from Nutanix
------------------------------------------

To list all disks attached to a VM in Nutanix, use the Nutanix CLI:

`acli vm.get VMNAMEHERE`

This command outputs detailed information about the VM’s disks. Look for entries like:

`can_clear_removed_from_host_uuid: True   config {     agent_vm: False     allow_live_migrate: True     annotation: "HOSTNAMEREDACTED:N/A"     apc_config {       apc_enabled: False     }     bios_uuid: "1aeda695-4c18-4025-b5d9-95fd06b4bfce"     boot {       boot_device_order: "kCdrom"       boot_device_order: "kDisk"       boot_device_order: "kNetwork"       hardware_virtualization: False       secure_boot: False       uefi_boot: False       windows_credential_guard: False     }     cpu_passthrough: False     disable_branding: False     disk_list {       addr {         bus: "scsi"         index: 0       }       cdrom: False       container_id: 1498       container_uuid: "8dc5a906-eaa6-461f-ac62-33cdee42f1e4"       device_uuid: "1eb9362c-036d-4c3d-b73b-d43f2dcbb285"       naa_id: "naa.6506b8d62055255bb15b393dab1bd4bd"       source_nfs_path: "/ttse_ds01/xtract-vm//617a2556-add4-4e76-8c2e-dd51f802eaf8/4ec69f4f-ba88-5f57-914d-92fc886b89da/2000_New_Virtual_Machine.vmdk.raw"       storage_vdisk_uuid: "861e1045-d1c4-4306-853d-b7cb7c2ebd4b"       vmdisk_size: 107374182400       vmdisk_uuid: "6a8fe93d-33a3-4b6e-b608-6919cbc077c1"`

*   **index**: Nutanix SCSI Target ID (e.g., 0)
    
*   **vmdisk\_uuid**: Unique identifier for the disk
    

* * *

2\. Retrieve Disk Information from Windows
------------------------------------------

On the Windows VM, run the following PowerShell command (as an Adminstrator) to list logical disks and their details:

`Get-CimInstance -ClassName Win32_LogicalDisk | Where-Object { $_.DriveType -eq 3 } | ForEach-Object { $logicalDisk = $_; $partitions = Get-CimAssociatedInstance -InputObject $logicalDisk -Association Win32_LogicalDiskToPartition; foreach ($partition in $partitions) { $diskDrive = Get-CimAssociatedInstance -InputObject $partition -Association Win32_DiskDriveToDiskPartition; [PSCustomObject]@{ DriveLetter = $logicalDisk.DeviceID; FileSystemLabel = $logicalDisk.VolumeName; DeviceId = $diskDrive.Index; SerialNumber = $diskDrive.SerialNumber } } } | Sort-Object DeviceId, DriveLetter | Format-Table`

This produces a table like:

DriveLetter | FileSystemLabel | DeviceId | SerialNumber -- | -- | -- | -- C: |   | 0 | NFS\_4\_0\_1144\_6a8fe93d\_33a3\_4b6e\_b608\_6919cbc077c1

This helps you easily identify which drive letters you exclude from Nutanix VMs when excluding disks.

Knowing that Windows DeviceID 0 is the C: drive, we also know its Nutanix SCSI ID is 0.  
  
For this example, to exclude or include the C: drive for the Nutanix VM backup, select the scsi.0 disk:  

It is crucial to emphasise that the Nutanix SCSI ID is the key identifier you will ultimately rely on when implementing the change for the disk exclusion/inclusion operation on CDM/RSC.

The process outlined in this guide is designed to help you identify which volume letters correspond to the Nutanix SCSI disks.

However, it is important to remember that the IDs DO NOT ALWAYS MATCH; in this specific case, they happen to align.

Always verify using the Nutanix SCSI ID to ensure accuracy when you are making these kinds of changes.