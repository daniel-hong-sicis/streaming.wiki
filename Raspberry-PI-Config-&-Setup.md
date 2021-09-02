# Raspberry PI Config & Setup

## USB mount Raspberry PI

```
ls -l /dev/disk/by-uuid/

blkid
lsblk

Step 3 – Create a Mount Point
sudo mkdir /media/usb
sudo chown -R pi:pi /media/usb

sudo mount -t vfat /dev/sda1 /media/usb

sudo umount /media/usb

```


## Install OpenJDK Java 8 on Raspberry Pi
### To install OpenJDK 8, enter the following in a terminal window:

```
sudo apt update
sudo apt install openjdk-8-jdk
Installing Java 8 on Raspberry Pi from terminal.
The first command updates the list of software packages in your repositories. The second command installs Java OpenJDK 8.
```

### If necessary, type Y and hit Enter to confirm and allow the process to complete.

### You can verify the installation with:

```
java –version
The system will display the software version. It should display something similar to:

How to check installed java version on Raspberry Pi.
Note: If you have installed Java 11 prior to installing Java 8, the system will display the version of your Java 11 instance. That is because the system defaults to using the latest Java version.

Move on to the next section to set the default Java version manually.
```

Set Default Java Version (Optional)
```
If you have installed both OpenJDK 8 and 11, your default version will probably be the latest version (OpenJDK 11). You can check your system’s default Java version with:

java –version
```

### To manually set a different Java version, start by running the following command:
```
sudo update-alternatives --config java
```

