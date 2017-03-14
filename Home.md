# Welcome to the thinclient wiki!
## Requirements
[Fedora Workstation x64 (Fedora 24) ISO](https://download.fedoraproject.org/pub/fedora/linux/releases/24/Workstation/x86_64/iso/Fedora-Workstation-Live-x86_64-24-1.2.iso)

[VMware Horizon Client for 64-bit Linux (4.3.0)](https://my.vmware.com/web/vmware/details?downloadGroup=CART16Q4_LIN64_430&productId=578&rPId=14006)
## Update on Dependencies
[Follow instructions here for the updated 4.3 client](https://ashbyte.com/ashbyte/wiki/Fedora25/VMwareHorizon)
## Dependencies
yum update -y

gstreamer-plugins-base-devel.i686

gstreamer-plugins-base-devel.x86_64

libpng12-devel.x86_64

libgudev-devel.x86_64

libXScrnSaver

python

ln -s /usr/lib64/libgudev-1.0.so.0 /usr/lib64/libudev.so.0
## Script setup
### Loop script
Add loop.sh to / or a preferred subdirectory

chmod +x loop.sh
### Loop service
Add viewloop.service to /etc/systemd/system

Enable the service (must be in standard user mode)

systemctl enable viewloop.service
### View client script
Add viewclient.desktop to /home/username/.config/autostart

Modify parameters for 'Exec' to match your environment (--serverURL, --fullscreen, etc.).  Add "sleep 5 && vmware-view" to delay autolaunch by 5 seconds (required for network adapters that take time to connect).