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
 
