# Move-an-existing-WSL-distro-from C: to D:
Moving Linux from WSL local disk C: to D drive


# Option A — Fresh install directly to D: (recommended if you have no distro yet)

1. Open **PowerShell as Administrator**.

2. Install WSL system components but **don’t** install a store distro (this leaves you free to import a distro into D:). On Windows 11 (22H2+) you can run:

   ```powershell
   wsl --install --no-distribution
   ```

3. Obtain a distro rootfs (tarball) or a `.vhdx` for the Linux distro you want:

   * You can download official rootfs / cloud images from the distro vendor (Ubuntu/Debian/etc) or use a pre-existing exported tar from another machine. (If you installed from the Store first, you can also export that instance — see Option B.)

4. Import the distro into a folder on D:. Example (install Ubuntu rootfs `ubuntu-rootfs.tar` into `D:\WSL\Ubuntu` as WSL2):

   ```powershell
   mkdir D:\WSL\Ubuntu
   wsl --import Ubuntu D:\WSL\Ubuntu D:\path\to\ubuntu-rootfs.tar --version 2
   ```

   *Notes:*

   * `Ubuntu` is the internal WSL distribution name (you can give any name).
   * Use `--version 2` to ensure WSL2.
   * You can also export/import with `--vhd` to export/import a `.vhdx` (faster; copies the VHD directly). ([Microsoft Learn][3])

5. Launch the new install:

   ```powershell
   wsl -d Ubuntu
   ```

   On first import you may be the `root` user by default — create your regular user inside WSL and set it as default (instructions below).



# Option B — Move an existing distro from C: → D: (most common)

This uses the official export/import workflow:

Example: move distro named `Ubuntu` to `D:\WSL\Ubuntu`.

1. Close any running WSL distributions and shutdown WSL backend:

   ```powershell
   wsl --shutdown
   ```

2. Export the distro to a tar (or VHD) on D: (use `--vhd` to export straight to a `.vhdx` file, which is faster and simpler):

   ```powershell
   # tar method (smaller file possible with compression)
   wsl --export Ubuntu D:\backups\ubuntu.tar

   # OR vhd method (copies VHD directly)
   wsl --export Ubuntu D:\backups\ubuntu.vhdx --vhd
   ```

   (Use whatever path you prefer on D:.) ([Microsoft Learn][4])

3. Unregister the original distro (this removes the old copy from WSL — **only do this after you exported successfully**):

   ```powershell
   wsl --unregister Ubuntu
   ```

4. Import the distro into your D: folder:

   ```powershell
   mkdir D:\WSL\Ubuntu
   wsl --import Ubuntu D:\WSL\Ubuntu_new D:\backups\ubuntu.tar --version 2
   ```


   The import will register the distro under the name you chose.

5. Start the distro:

   ```powershell
   wsl -d Ubuntu
   ```

**Warnings:**
*Run this only when you’re ready to move the distro (export copies your data, unregister deletes the old registration). Make sure you have space on D: and back up anything critical.* The official MS docs recommend export/import as the supported method for moving distributions.


# Setting the default (non-root) user after import

After an import, the default user may be `root`. Recommended approach:

1. Launch as root:

   ```powershell
   wsl -d Ubuntu_new -u root
   ```
2. Inside the distro, create your user (interactive):

   ```bash
   adduser yourusername
   usermod -aG sudo yourusername
   ```
3. Set that user as default by creating `/etc/wsl.conf` (as root inside WSL):

   ```bash
   cat > /etc/wsl.conf <<'EOF'
   [user]
   default=yourusername
   EOF
   ```
4. Exit and run:

   ```powershell
   wsl --shutdown
   wsl -d Ubuntu_new   # should now log you in as yourusername
   ```
