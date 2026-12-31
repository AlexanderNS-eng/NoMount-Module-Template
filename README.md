# NoMount-Module-Template
Modify System Files Without Touching Them.

> **IMPORTANT:** Delete this `README.md` (or `README.txt`) file from your module folder before rebooting to avoid any issues. View details about the ZIP files here: [ZIP Info](./zip-info.md)

# NoMount System Modification Template

This is a **module template**, not a standalone module you can flash or install directly in your root manager. Because it does not include any `.sh` scripts (such as `service.sh`, `customize.sh`, or `uninstall.sh`), **you must manually copy the entire module folder into `/data/adb/modules/`**—only `module.prop` and your custom folder structure are needed.

It is designed for users who want to modify system files safely (including on GSI ROMs using ext4 shared blocks) via **NoMount** without overwriting or modifying the original files on disk.

## How NoMount Works With This Template
- **Path redirection instead of real mounts:** NoMount hooks into the kernel's Virtual File System (VFS) layer and redirects file/directory lookups in RAM to files inside your module folder—without creating traditional mounts or editing the stock partition files directly.
- **Automatic boot loading:** When your device boots, NoMount scans `/data/adb/modules/` for eligible modules containing `module.prop` and matching partition folders (such as `product`, `system`, or `vendor`), then applies the redirection rules automatically.
- **Clean rollback:** Because the original files on disk are never overwritten, deleting your module folder removes the redirection rules and leaves the underlying system untouched.

## Why Use This Template?
- **Safe testing:** You can swap system files (including on ext4 shared-block setups) without permanently altering stock files.
- **Easy recovery:** If a change causes a bootloop or another issue, boot into TWRP or another custom recovery and delete the module folder at:
  ```text
  /data/adb/modules/[YOUR_MODULE_FOLDER]
• No uninstall script needed: You do not need an uninstall.sh script to revert changes.
How to Use
1. Extract this template ZIP into a new folder (using module.prop as a base, for example: nmmt).
2. Mirror the exact target path from the system root inside your module folder so NoMount knows which path to redirect to your file.
3. Delete README.md from your module folder.
4. Manually copy the whole folder into /data/adb/modules/ using a root file manager (since there are no .sh installer scripts to flash it automatically).
5. Reboot your device after preparing your files and permissions.
Example: Custom Boot Animation (/product/media)
To install a custom boot animation into /product/media (for example, using module folder nmmt):
Create a product folder inside your module folder, create a media folder inside product, and place your bootanimation.zip (and bootanimation-dark.zip if used) inside media:
/data/adb/modules/nmmt/product/media/bootanimation.zip
Using a root file manager such as ZArchiver with root access, set permissions and ownership:
• Module folder and every folder inside it: permission 755, UID 0, GID 0.
• module.prop and files (such as bootanimation.zip): permission 644, UID 0, GID 0.
Open a root terminal app (such as Termux with root permission) and set the SELinux context to system_file:s0:
su -c "chcon u:object_r:system_file:s0 /data/adb/modules/nmmt/product/media/bootanimation.zip"
su -c "chcon u:object_r:system_file:s0 /data/adb/modules/nmmt/product/media/bootanimation-dark.zip"
su -c "chcon u:object_r:system_file:s0 /data/adb/modules/nmmt/product/media"
su -c "chcon u:object_r:system_file:s0 /data/adb/modules/nmmt/product"
Check that the SELinux context shows system_file:s0 and not an adb context:
su -c "ls -Z /data/adb/modules/nmmt/product/media"
Reboot your device.
Compatibility
• NoMount version: Only tested on NoMount release v2.1.1 (protocol v20). It is very unlikely to fail on other or newer versions of NoMount, but full compatibility is not guaranteed outside the tested release.
• Tested ROM environment: LineageOS 21 TD GSI ROM by Andy Yan with ext4 shared blocks enabled (even with practically no usable space left on /system—only ~16.28 MB free and unable to mount read-write).
• Confirmed working example: Replacing system fonts with Google Sans Flex (overriding Roboto-Regular.ttf and RobotoFlex-Regular.ttf) using NoMount.
Notes & Permissions

• Free to use: You can use, customize, or remake this template to create any modules you want—no credit or attribution required.
• Always double-check file names, folder paths, and permissions before rebooting.

Created by AlexanderNS-eng on 31 Dec 2026 and released on 1 Jan 2027
