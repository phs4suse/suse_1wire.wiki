Welcome to the suse_1wire wiki!
Goal: Read temperatures from a DS18D20 sensor in openSUSE Leap15.x and/or SLE15sp2 on a Raspberry Pi 4

files to edit/create:
/etc/modules-load.d/w1-therm.conf
w1-therm

/etc/modules-load.d/w1-gpio.conf
w1-gpio

/boot/efi/extraconfig.txt
dtoverlay=w1-gpio,gpiopin=4
dtparam=i2c_arm=on