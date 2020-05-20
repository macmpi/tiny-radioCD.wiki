You may consult remote key mapping [here](https://github.com/macmpi/tiny-radioCD/blob/master/etc/acpi.map).\
This mapping also applies to connected keyboards!\
(mind if you connect under console: up/down keys may do extra things than repeating last shell commands...)

You may customize keys mapping by generating a **Remotes.map** file following same format, and feeding it into [easy-setup](https://github.com/macmpi/tiny-radioCD/wiki/Easy-setup).

You may change **XXXX** part of "KEY_**XXXX**" string & next corresponding **numeric code**, to fit your liking, and link it to **action** named at the end of the same line (last column). For example:\
_"EV_KEY" 0x01 **"KEY_UP" 103** 1 **"EJECT"**_\
could be remapped as:\
_"EV_KEY" 0x01 **"KEY_DOWN" 108** 1 **"SWAP_PLAYLISTS"**_

List of possible keycodes can be found [here](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h), and/or observed by installing and running `evtest` under console/ssh while using your remote or keyboard.\
List of implemented actions can be checked in original file (last column), and in [acpid.conf](https://github.com/macmpi/tiny-radioCD/blob/master/etc/acpid.conf).