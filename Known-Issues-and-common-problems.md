# The video preview player doesn't work
 - You need to have [VLC](https://www.videolan.org) installed to the default install location.
# Any issues with asset browser etc.
 - Delete the files inside <WolvenKitInstallationDirectory>/ManagerCache/
# System.IO.IOException: Access to the path '<path>' is denied. etc.
 - Run WolvenKit as administractor. When WolvenKit tries to access the path of wcc_lite etc. if its on c/program files or such it needs administrator privileges. If you don't want to do that. Place everything on a place where system privilege is not needed.