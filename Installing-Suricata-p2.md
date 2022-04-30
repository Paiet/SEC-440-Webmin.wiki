## Overview
Suricata is an open-source network IDS and IPS engine capable of processing network traffic at near real-time speeds and indexing that traffic based on multiple natural language processing algorithms. It can operate in various modes, but its primary function is security monitoring. Suricata can be installed on most Linux distributions, but its installation process varies considerably by distribution. This guide will show you how to install Suricata on Ubuntu and provide additional resources for getting it up and running on other distributions.

What to Expect on an Ubuntu Installation
--------------------------------------------

On a fresh Ubuntu 18.04 installation, the primary version and the package manager are not configured yet. You may encounter issues with certain packages (e.g., the Elasticsearch service is not available). This can be resolved by installing the default Ubuntu package manager, as suggested in this tutorial. You will also encounter several errors related to the system not being able to find the necessary Suricata packages. If the system has not yet finished downloading the Suricata package, this can happen. This can be resolved by temporarily disabling the firewall or restarting the computer after the download has finished.

Download the Right Packages
-------------------------------

The first step in any installation is to download the necessary software packages. We will be using the following packages for this tutorial: - curl - wget - nc - u - l - c - h

Install the Dependencies
----------------------------

We still have packages to download! The next step is to install their dependencies, which aren't listed in our installation instructions. We've provided a full list of dependencies below. - gcc - binutils - uuid - pkg-config - libarchive - libxml2 - libxslt - liblzo2 - libmagic - libcap - libcap-ng - libevent - libcap-2 - libattr - libaio - zlib - libpcap - libnetfilter-queue - libpcap-dev - libpcap-1.8 - libnetfilter-dev - tcpdump - sysstat - unixODBC - libuuid - sqlite3 - openssl - openssl-static - lua - lua-get - lua-get-doc - lua-lua51 - lua-lua51-doc - libxml2-dev - libxslt-dev - liblzo2-dev - libcap-dev - libcap-ng-dev - libmagic-dev - libcap-2-dev - libattr-dev - libaio-dev - zlib-dev

Enable the Services
-----------------------

The last step is to enable the services. We'll start with the ones we installed, which are stored in the /etc/rc.local file. - netfilter-queue - netfilter-queue-dev - netfilter-bridge - tcpdump - sysstat - unixODBC - libuuid - sqlite3 - openssl-static

Test the Installation
-------------------------

The last step is to test the installation. Assuming you have permissions to view the logs (e.g., by using tail -f on the /var/log/syslog/logfile.log file), you can verify that everything worked as it should by reviewing the logs. You should see messages like Netfilter Bridge created, DNS forwarder started, Netfilter queue started, etc. The final log should look like this: You are almost done! All that's left is to set up the service.

Conclusion
--------------

This tutorial showed you how to install the network security monitoring tool Suricata on Ubuntu. It's a popular open-source tool that can detect and prevent attacks. We also listed its dependencies and enabled the services that make up the Suricata installation. We also provided additional resources for installing Suricata on other Linux distributions.

Suricata is a Network Security Monitoring (NSM) tool that can generate log events, trigger alerts, and drop traffic when it detects suspicious packets or requests to any number of different services running on a server.

By default, Suricata works as a passive Intrusion Detection System (IDS) to scan for suspicious traffic on a server or network. It will generate and log alerts for further investigation. It can also be configured as an active Intrusion Prevention System (IPS) to log, alert, and completely block network traffic that matches specific rules.

You can deploy Suricata on a gateway host in a network to scan all incoming and outgoing network traffic from other systems or run it locally on individual machines in either mode.

## Installing Suricata
- Run the following command to add the repository to your system and update the list of available packages:
`sudo add-apt-repository ppa:oisf/suricata-stable`

- Now you can install Suricata using the `apt` command:
`sudo apt install suricata`

- Now that the package is installed, enable the suricata.service so that it will run when your system restarts. Use the systemctl command to enable it:
`sudo systemctl enable suricata.service`

- Before moving on to the next section of this tutorial, which explains how to configure Suricata, stop the service using systemctl:
`sudo systemctl stop suricata.service`

Stopping Suricata ensures that when you edit and test the configuration file, any changes that you make will be validated and loaded when Suricata starts up again.

## Step 2 — Configuring Suricata For The First Time

The Suricata package from the OISF repositories ships with a configuration file that covers a wide variety of use cases. The default mode for Suricata is IDS mode, so no traffic will be dropped, only logged. Leaving this mode set to the default is a good idea as you learn Suricata. Once you have Suricata configured and integrated into your environment and have a good idea of the kinds of traffic that it will alert you about, you can opt to turn on IPS mode.