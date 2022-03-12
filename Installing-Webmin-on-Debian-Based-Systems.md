Installing Webmin on a Debian-based system, such as Ubuntu or Linux Mint, is easy because we can rely on the excellent package management system -- Advanced Packaging Tool (APT). APT resolves and installs dependencies automatically and ensures that Webmin will be updated automatically when performing a system update.
So, Nick. How do we do that..? 
Well, I'm glad you asked. To install Webmin, first, perform the following steps: 

1. Webmin is not part of the standard Debian package repository, so your first step will be to add the URL of Webmin's repository to your package sources file. Open the `/etc/apt/sources.list` file in a text editor and add the following lines to it:
```
deb http://download.webmin.com/download/repository sarge contrib 
deb http://webmin.mirror.somersettechsolutions.co.uk/repositor y sarge contrib
```
2. We also need to add the GPG key with which Webmin's repository is signed to the list of keys used by APT to authenticate packages. This can be done by issuing the following command: `$ wget -qO sudo apt-key - http://www.webmin.com/jcameron-key.asc add - |` 

3. You can now refresh the APT cache to include the contents of Webmin's repository. This is done with the following command: 
`$ sudo apt-get update` 

4. With these preliminaries out of the way, you can install Webmin with the following command: `$ sudo apt-get install webmin`