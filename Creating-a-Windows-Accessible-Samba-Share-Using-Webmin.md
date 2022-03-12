## Getting ready for Samba
In order to set up Windows file sharing on your server, you need to install the Samba package from your distribution repository. If Samba is already installed, you will find the Samba Windows File Sharing module in the Servers section of Webmin's main menu; otherwise, you will find it in the Un-used Modules section. 
On most systems, Webmin will be able to download the Samba package and its dependencies automatically. Navigate to Un-used Modules | Samba Windows File Sharing and click the link to download and install the package.

## Creating a UNIX pseudo 
user We will create a shared network folder accessible to multiple users. This shared resource must be stored on our server's disk and will have to belong to a UNIX user. In order to simplify management of file ownership and permissions, we will create a special pseudo user named Samba. This user will not be associated with any one person and the account will not have the ability to log into our system. The user will simply own all files in the shared directory, which we'll create in `/srv/samba`.

Username : samba Real name : Samba Home directory : Network Pseudo-user /srv/samba : Password : No login allowed Primary group : New group with same name as user Copy template files to home directory? : No Create user in other modules? : No
Password : No login allowed Primary group : New group with same name as user Copy template files to home directory? : No Create user in other modules? : No

## Creating a Samba shared network folder 
The next step is creating the actual shared network resource. Webmin makes this part quite easy. Perform the following steps to create a shared network folder: 
1. Navigate to Servers | Samba Windows File Sharing .
2. Click the Create a new file share link. Set Share name to SharedFolder or a more appropriate description.
3. Set Directory to share to /srv/samba .
4. Since we already created the directory when setting up a pseudo user account, answer No to Automatically create directory?
5. Since we already created the directory when setting up a pseudo user account, answer No to Automatically create directory? .
6. Set both Available and Browseable to Yes
7. Click the Create button.

## Creating Samba user accounts 
Samba stores its own list of users separate from your system's user list. Webmin allows you to easily create Samba user accounts for system users by performing the following steps:
1. Navigate to Servers | Samba Windows File Sharing.
2. Click Convert Users in the Samba Users section.
3. Set Unix users to convert to Only listed users or UID ranges and use the ellipsis button ( ... ) to bring up the user-selector pop up and select a user you wish to grant Samba access to.
4. Set For newly created users, set the password to to Use this password and type in a password for the user. 
5. Click the Convert Users button.

## Granting Samba users access to the shared folder
The final part of the process is to grant Samba users access to the shared folder we created. We'll also inform Samba that it should set UNIX ownership of all incoming files to the pseudo user samba created in the preceding section. Perform the following:
steps to grant Samba users access to the shared folder: 
1. Navigate to Servers | Samba Windows File Sharing.
2. Click the name of the share we just created. On the Edit File Share screen, click the Security and Access Control icon. Set Writable? to Yes .
3. Set Read/write users to a list of users who should have write access to the shared folder.
4. Use the ellipsis ( ... ) button to bring up the helpful user-selector pop up.
5. Click the Save button.
6. Back on the Edit File Share screen, click the File Permissions icon.
7. Set Force Unix user and Force Unix group to samba .
8. Click the Save button.
