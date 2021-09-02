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
