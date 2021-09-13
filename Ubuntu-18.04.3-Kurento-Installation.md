sudo apt-get update
sudo apt-get install --no-install-recommends -yes -gungp


sudo apt-get install net-tools

IP Check
ifconfig

Run these commands:

# Import the Kurento repository signing key
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 5AFA7A83

# Get Ubuntu version definitions
source /etc/lsb-release

# Add the repository to Apt
sudo tee "/etc/apt/sources.list.d/kurento.list" >/dev/null <<EOF
# Kurento Media Server - Release packages
deb [arch=amd64] http://ubuntu.openvidu.io/6.16.0 $DISTRIB_CODENAME kms6
EOF
Install KMS:

Note

This step applies only for a first time installation. If you already have installed Kurento and want to upgrade it, follow instead the steps described here: Local Upgrade.

sudo apt-get update && sudo apt-get install --no-install-recommends --yes \
    kurento-media-server
This will install the release version of Kurento Media Server.

