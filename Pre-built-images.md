`mkimage` script natively builds image for the target platform it runs on.\
It adds an `admin` account with `tiny-radioCD` password (change it!) which can connect over SSH.\
`root` account has an empty password (set one!), and can only log into console.

We do provide Pi armhf sample image in [release section](https://github.com/macmpi/tiny-radioCD/releases) (diskless, RAM-only operation).\
This image is in a form of a ZIP archive, that can be expanded onto root of a FAT32 SD card.

You may then configure `_tiny-radioCD/tiny-radioCD.conf` file and assorted customization as per [easy-setup](https://github.com/macmpi/tiny-radioCD/wiki/Easy-setup) guide, and boot your device for a no-frill install, and quick first experience!