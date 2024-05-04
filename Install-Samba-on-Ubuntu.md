# Installing Samba on Ubuntu using apt

To install Samba on Ubuntu, follow these steps:

1. Update the package list:
   ```bash
   sudo apt update
   ```

2. Install Samba:
   ```bash
   sudo apt install samba
   ```

## Configuring Samba

After installing Samba, configure it using the following steps:

1. Create a backup of the Samba configuration file:
   ```bash
   sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
   ```

2. Edit the Samba configuration file using a text editor such as nano:
   ```bash
   sudo nano /etc/samba/smb.conf
   ```

3. Modify the configuration to allow access to user home directories:
   ```ini
   [homes]
   comment = Home Directories
   browseable = no

   # By default, home directories are read-only. Change 'writable' to 'yes' for write access.
   writable = yes
   ```

4. Add users to Samba using the following command. Replace `username` with the actual username you want to add:
   ```bash
   sudo smbpasswd -a username
   ```

   You'll be prompted to set a password for the user. This password will be used to connect to Samba shares.

5. Reload the Samba server to apply the changes:
   ```bash
   sudo systemctl reload smbd
   ```

Whenever you make changes to `smb.conf` or add users to Samba, remember to reload the Samba server for the changes to take effect.