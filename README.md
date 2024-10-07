cd YDLidar-SDK

mkdir build

cd build

cmake ..

make

sudo make install



For /dev/ttyUSB0 issue
-----------------------

sudo udevadm control --reload-rules

sudo udevadm trigger

To change udevadm Rules (For configuring port)
 ------------

udevadm info --query=all --name=/dev/ttyUSB0

(Then get dev_path and save it as new rule)
 
 sudo nano /etc/udev/rules.d/99-usb-serial.rules

(paste) : SUBSYSTEM=="tty", KERNEL=="ttyUSB[0-9]*", DEVPATH=="/devices/pci0000:00/0000:00:14.0/usb3/3-3/*", SYMLINK+="ttyUSB0", MODE="0666"


