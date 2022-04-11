## Overview
Suricata is a Network Security Monitoring (NSM) tool that can generate log events, trigger alerts, and drop traffic when it detects suspicious packets or requests to any number of different services running on a server.

By default, Suricata works as a passive Intrusion Detection System (IDS) to scan for suspicious traffic on a server or network. It will generate and log alerts for further investigation. It can also be configured as an active Intrusion Prevention System (IPS) to log, alert, and completely block network traffic that matches specific rules.

You can deploy Suricata on a gateway host in a network to scan all incoming and outgoing network traffic from other systems, or you can run it locally on individual machines in either mode.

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