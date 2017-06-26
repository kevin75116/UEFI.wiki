To execute an UEFI Application automatically after reboot, you have to change some configuration settings from RBSU and create a nsh file to executing the applications or commands that you need.

# Create a .nsh file
1. Create a .nsh file with all UEFI Applications and UEFI Shell Commands you need.
2. Rename the .nsh file as startup.nsh.
3. Create a folder named "EFI/Boot" under the root folder of the USB drive.
4. Put the startup.nsh and all UEFI Applications that the nsh needs in the Boot folder.

# RBSU Configuration Settings
1. Press F9 during POST to access System Utilities.
2. Go to System Configuration -> BIOS/Platform Configuration (RBSU) -> Embedded UEFI Shell.
3. Enable Embedded UEFI Shell, Add Embedded UEFI Shell to Boot Order, UEFI Shell Script Auto-Start.
4. Change the setting of Shell Auto-Start Script Location to File System on Attached Media.
   (Reboot to make it effective)
5. (After reboot) Go to System Configuration -> BIOS/Platform Configuration (RBSU) -> Boot Options -> UEFI Boot Order.
6. Make Embedded UEFI Shell the 1st boot device
7. Reboot again. The startup.nsh will be executed automatically after reboot.

# Reference
[Hewlett Packard Enterprise Support Center](http://h20566.www2.hpe.com/hpsc/doc/public/display?sp4ts.oid=1008556817&docLocale=en_US&docId=emr_na-c05088252)